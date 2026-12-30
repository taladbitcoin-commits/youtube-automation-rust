# YouTube Automation Studio — Rust v1.0.0

เว็บแอปที่รันบนเครื่องของคุณเอง ใช้เปลี่ยนไอเดียเป็นวิดีโอ แล้วอัปโหลดขึ้น YouTube — เวอร์ชัน **Rust** (Axum + Tokio + rusqlite) คอมไพล์เป็นไฟล์เดียว (single binary) ไม่ต้องติดตั้ง Python หรือ Node.js

> **เครดิตต้นฉบับ:** โปรเจกต์นี้เป็นเวอร์ชันพอร์ต/ต่อยอดจากต้นฉบับ Python [UncleLabsBlacksmith/YouTube-Automation](https://github.com/UncleLabsBlacksmith/YouTube-Automation) โดย UncleLabsBlacksmith (ลุงวิศวกร) ขอบคุณต้นฉบับสำหรับไอเดียและโครงสร้างฟีเจอร์

**ทำอะไรได้บ้าง**

- พิมพ์ไอเดีย แล้วให้ AI เขียนชื่อ คำอธิบาย และพรอมป์ต์ของแต่ละซีน (storyboard)
- สร้างวิดีโอผ่าน OpenRouter แล้วรวมทุกซีนเป็นไฟล์ MP4 เดียวด้วย FFmpeg พร้อมซับไตเติล `.srt` และ burn-in
- ใส่เสียงพากย์ ElevenLabs Eleven v3 (ใช้คีย์ OpenRouter เดียวกัน)
- ประเมินค่าใช้จ่ายล่วงหน้า (USD) ก่อนเริ่มสร้างจริง
- อัปโหลดขึ้น YouTube แบบ chunked resumable (2 MB) พร้อม retry/backoff
- ดูสถิติช่องและ YouTube Analytics ย้อนหลัง 28 วัน
- จัดการหลายช่องแยกกันด้วย workspaces, ดูความคืบหน้าแบบเรียลไทม์ผ่าน SSE

## สารบัญ

1. [สิ่งที่ต้องเตรียม](#1-สิ่งที่ต้องเตรียม)
2. [ติดตั้งและคอมไพล์](#2-ติดตั้งและคอมไพล์)
3. [สร้างโปรเจกต์ใน Google Cloud และเปิด YouTube API](#3-สร้างโปรเจกต์ใน-google-cloud-และเปิด-youtube-api)
4. [สร้าง OAuth 2.0 Client](#4-สร้าง-oauth-20-client)
5. [เปิดโปรแกรมและเชื่อมต่อช่อง](#5-เปิดโปรแกรมและเชื่อมต่อช่อง)
6. [สร้างและอัปโหลดวิดีโอแรก](#6-สร้างและอัปโหลดวิดีโอแรก)
7. [โควตาและข้อจำกัด](#7-โควตาและข้อจำกัด)
8. [แก้ปัญหาที่พบบ่อย](#8-แก้ปัญหาที่พบบ่อย)
9. [ความปลอดภัย](#9-ความปลอดภัย)
10. [สำหรับนักพัฒนา](#10-สำหรับนักพัฒนา)
11. [ผลทดสอบจริง](#11-ผลทดสอบจริง)

## 1. สิ่งที่ต้องเตรียม

| สิ่งที่ต้องมี | ใช้ทำอะไร |
|---|---|
| [Rust](https://rustup.rs/) stable (edition 2021) | คอมไพล์หรือรันโปรแกรม (ถ้าใช้ binary ที่คอมไพล์แล้วไม่ต้องมี) |
| [FFmpeg และ FFprobe](https://ffmpeg.org/download.html) ใน `PATH` | รวมซีน ใส่เสียงพากย์ และ burn-in ซับไตเติล |
| บัญชี Google ที่มีช่อง YouTube | อัปโหลดวิดีโอ |
| [OpenRouter API key](https://openrouter.ai/keys) และเครดิต | สร้างพรอมป์ต์ วิดีโอ และเสียง (มีค่าใช้จ่าย) |
| ไฟล์ Google OAuth2 Desktop Client (`client_secret*.json`) | เชื่อมต่อช่อง YouTube (ดูข้อ 3–4) |

## 2. ติดตั้งและคอมไพล์

```bash
git clone https://github.com/taladbitcoin-commits/youtube-automation-rust.git
cd youtube-automation-rust
cargo test
cargo run --release
```

หรือคอมไพล์เป็น binary เดียว:

```bash
cargo build --release
# binary อยู่ที่ target/release/youtube-automation-studio (Windows: .exe)
```

ตรวจว่าเรียก FFmpeg ได้: `ffmpeg -version` และ `ffprobe -version` ถ้าไม่พบ ให้เพิ่ม FFmpeg ใน `PATH` หรือกำหนด `FFMPEG_PATH` / `FFPROBE_PATH` ใน `.env`

## 3. สร้างโปรเจกต์ใน Google Cloud และเปิด YouTube API

> ชื่อเมนูอ้างอิง Google Cloud Console ช่วงธันวาคม 2026 หน้าจอจริงอาจต่างไปเล็กน้อย

1. เปิด [Google Cloud Console](https://console.cloud.google.com/) แล้วล็อกอิน
2. กดตัวเลือกโปรเจกต์ที่แถบด้านบน เลือก **New Project** ตั้งชื่อ เช่น `youtube-automation` แล้วกด **Create**
3. **เลือกโปรเจกต์ที่เพิ่งสร้าง** จากแถบด้านบน (ตรวจชื่อโปรเจกต์ก่อนทำทุกขั้นตอนถัดไป)
4. เปิดหน้า [YouTube Data API v3](https://console.cloud.google.com/apis/library/youtube.googleapis.com) แล้วกด **Enable**
5. เปิดหน้า YouTube Analytics API ใน API Library เช่นกัน แล้วกด **Enable** (จำเป็นสำหรับหน้า Analytics)

## 4. สร้าง OAuth 2.0 Client

1. ไปที่ **Google Auth platform → Branding** ถ้ายังไม่เคยตั้งค่า กด **Get started** กรอก App name เช่น `YouTube Automation Studio` และ User support email
2. ที่ **Audience** เลือก **External** แล้วเพิ่มอีเมลของคุณใน **Test users** (แอปสถานะ Testing ล็อกอินได้เฉพาะ Test users และต้องเชื่อมต่อใหม่ทุก 7 วัน)
3. ที่ **Data Access** เพิ่ม scopes: `https://www.googleapis.com/auth/youtube.upload`, `https://www.googleapis.com/auth/youtube.readonly` และ `https://www.googleapis.com/auth/yt-analytics.readonly`
4. ไปที่ **Clients → Create client** เลือก Application type เป็น **Desktop app** (อย่าเลือก Web application) ตั้งชื่อ เช่น `Studio Desktop` แล้วกด **Create**
5. **ดาวน์โหลดไฟล์ JSON ทันที** เพราะ Google ให้ดู client secret ฉบับเต็มได้ครั้งเดียวตอนสร้าง
6. วางไฟล์ไว้ข้าง binary/โฟลเดอร์โปรแกรม ชื่อต้องขึ้นต้นด้วย `client_secret` ลงท้าย `.json` และมีเพียงไฟล์เดียว ไฟล์ที่ถูกต้องขึ้นต้นด้วย `{"installed":`

## 5. เปิดโปรแกรมและเชื่อมต่อช่อง

1. รันโปรแกรม (`cargo run --release` หรือ binary ที่คอมไพล์แล้ว)
2. เปิด <http://localhost:5077> บนเครื่องที่รันโปรแกรม (เปลี่ยนพอร์ตด้วย `STUDIO_PORT`)
3. ใส่ OpenRouter API key ในหน้า Settings หรือในไฟล์ `.env` (`OPENROUTER_API_KEY=...`) แล้วบันทึก
4. กด **เชื่อมต่อช่อง** เลือกบัญชี Google และช่องที่ต้องการ อนุญาตสิทธิ์ให้ครบ
5. ถ้าพบ "Google hasn't verified this app" ตรวจว่าเป็นแอปที่คุณสร้างเอง แล้วกด **Continue / Advanced**

## 6. สร้างและอัปโหลดวิดีโอแรก

1. พิมพ์ไอเดียในหน้าสตูดิโอ เลือกจำนวนซีน สัดส่วนภาพ เสียงพากย์ และการมองเห็น (แนะนำเริ่มจาก **Private**)
2. กดสร้างพรอมป์ต์ แล้วตรวจแก้ชื่อ คำอธิบาย และแต่ละซีน
3. ดูตัวเลขประเมินค่าใช้จ่ายก่อนกดสร้างจริง (เริ่มใช้เครดิต OpenRouter ตั้งแต่ขั้นตอนนี้)
4. เมื่อสร้างเสร็จ ดูวิดีโอเพื่อตรวจ แล้วกดอัปโหลด

## 7. โควตาและข้อจำกัด

- โควตาเริ่มต้นต่อโปรเจกต์ Google Cloud: อัปโหลดวิดีโอ (`videos.insert`) ประมาณ 100 ครั้ง/วัน คำสั่งอื่นรวม 10,000 หน่วย/วัน (Google อาจเปลี่ยนแปลงได้)
- โควตารีเซ็ตเที่ยงคืนเวลาแปซิฟิก
- ค่าใช้จ่าย OpenRouter คิดตามโมเดลที่ใช้จริง ตัวเลขประเมินในโปรแกรมเป็นค่าประมาณเท่านั้น
- แอป OAuth สถานะ Testing ต้องเชื่อมต่อช่องใหม่ทุก 7 วัน

## 8. แก้ปัญหาที่พบบ่อย

| อาการ | วิธีแก้ |
|---|---|
| `Error 403: access_denied` | เพิ่มอีเมลที่ใช้ล็อกอินใน Audience → Test users |
| `redirect_uri_mismatch` | สร้าง Client ใหม่เป็นแบบ Desktop app |
| โปรแกรมหา `client_secret*.json` ไม่เจอ | วางไฟล์ข้าง binary เหลือไว้ไฟล์เดียว ชื่อขึ้นต้น `client_secret` |
| เชื่อมต่อช่องหมดอายุ / RefreshError | เชื่อมต่อช่องใหม่ (สถานะ Testing หมดอายุทุก 7 วัน) |
| ไม่พบ FFmpeg | ติดตั้ง FFmpeg เพิ่มใน `PATH` หรือกำหนด `FFMPEG_PATH` ใน `.env` |
| อัปโหลดค้าง/ไม่แน่ใจว่าขึ้นหรือยัง | เช็กใน YouTube Studio ก่อนส่งใหม่ เพราะคลิปอาจขึ้นไปแล้ว |

## 9. ความปลอดภัย

- **ห้ามแชร์หรือ commit ไฟล์ลับ** ได้แก่ `.env`, `client_secret*.json` และโฟลเดอร์ข้อมูล (`STUDIO_DATA`) ซึ่งเก็บ token ของช่องไว้ ไฟล์เหล่านี้อยู่ใน `.gitignore` แล้ว
- โปรแกรมเปิดรับการเชื่อมต่อที่ `0.0.0.0:5077` และไม่มีระบบล็อกอินในตัว คนที่เข้าหน้าเว็บได้จะสั่งอัปโหลดและใช้เครดิตของคุณได้ ใช้เฉพาะเครือข่ายที่ไว้ใจ ตั้ง `STUDIO_API_TOKEN` และ `TRUSTED_HOSTS` และอย่าเปิดพอร์ตสู่อินเทอร์เน็ต
- ถ้า API key หรือ client secret หลุด ให้ลบ/สร้างใหม่ทันที ถ้า token ช่องหลุด ให้ถอนสิทธิ์แอปที่ [Google Account connections](https://myaccount.google.com/connections)

## 10. สำหรับนักพัฒนา

| ไฟล์ | หน้าที่ |
|---|---|
| `src/main.rs` | HTTP server (Axum), routes, embedded UI, graceful shutdown |
| `src/studio.rs` | SQLite store, SSE, cost estimator, worker, render & upload |
| `src/providers.rs` | OpenRouter, ElevenLabs, OAuth2 PKCE, chunked upload, Analytics |
| `src/media.rs` | FFmpeg/FFprobe, ซับไตเติล `.srt` และ burn-in |
| `src/security.rs` | `TRUSTED_HOSTS`, token check แบบ constant-time, workspace sanitizer |
| `assets/index.html` | หน้าเว็บ UI ที่ฝังลงใน binary (rust-embed) |
| `youtube_automation_studio_rust_v1_0_0.html` | คู่มือภาษาไทยฉบับละเอียดเดิม (เปิดในเบราว์เซอร์) |

ตัวแปรสภาพแวดล้อมหลัก: `OPENROUTER_API_KEY`, `OPENROUTER_MODEL`, `ELEVENLABS_VOICE_ID`, `YOUTUBE_API_KEY`, `YOUTUBE_CHANNEL_ID`, `STUDIO_PORT` (ค่าเริ่มต้น 5077), `STUDIO_DATA`, `STUDIO_API_TOKEN`, `TRUSTED_HOSTS`, `FFMPEG_PATH`, `FFPROBE_PATH`

API หลัก: `GET /api/state`, `GET /api/events` (SSE), `POST /api/estimate`, `POST /api/plan`, `POST /api/connect`, `GET /api/channel`, `GET /api/analytics`, `GET/POST /api/workspaces`

## 11. ผลทดสอบจริง

ทดสอบ 30 ธันวาคม 2026 บน Linux x86_64 (local เท่านั้น ไม่ใส่ API key จริง): เดิมคอมไพล์ไม่ผ่าน borrow error `E0500` ที่ `src/studio.rs:782` แก้โดย clone `title`/`description`/`privacy` ก่อนเรียก upload (อยู่ในโค้ดชุดนี้แล้ว) จากนั้น `cargo test` ผ่าน 10/10, `cargo build --release` ได้ binary ประมาณ 12 MB, รันจริง `GET /` 200, `GET /api/state` 200

> หมายเหตุ: ขั้นตอน Google Cloud ในข้อ 3–4 และตัวเลขโควตาเรียบเรียงจากคู่มือต้นฉบับ/คู่มือเดิมของเวอร์ชันนี้ ยังไม่ได้ทดสอบเชื่อมต่อช่อง YouTube จริงด้วยบัญชีจริง

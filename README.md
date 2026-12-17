# Discord Super Bot (ภาษาไทย)

บอทดิสคอร์ดรวมฟีเจอร์: ยืนยันตัวตน, anti-nuke/anti-spam, log ระบบ, สำรองข้อมูล, เพลง 24/7,
AI แชทจำข้อมูลผู้ใช้ + อ่านรูปได้, และ DM broadcast แบบจำกัดจำนวน

> ⚠️ **สำคัญ:** Token ที่คุณส่งมาในแชทก่อนหน้านี้ (`MTU4MzAx...`) ถือว่า "หลุด" แล้ว
> ไปที่ https://discord.com/developers/applications → เลือกแอปของคุณ → แท็บ **Bot** → กด **Reset Token**
> แล้วใช้ Token ใหม่เท่านั้น ห้ามใช้ตัวเก่าเด็ดขาด

---

## ฟีเจอร์ที่รวมอยู่ในบอทนี้

| หมวด | คำสั่ง / การทำงาน |
|---|---|
| ยืนยันตัวตน | `/verify-setup` → ปุ่ม + โจทย์กันบอท + การ์ดต้อนรับสวยๆ |
| Auto-setup ระบบป้องกัน | `/protect-setup` (สร้างห้อง log + ยศยืนยันตัวตนให้อัตโนมัติ) |
| Anti-nuke | อัตโนมัติ (เตะบอทที่ลบห้อง/แบนถี่เกิน 5 ครั้ง/3 วิ) + `/antinuke-whitelist` |
| Anti-spam | อัตโนมัติ (ข้อความถี่/ซ้ำ/mention spam) |
| Log สมาชิกใหม่ + ตรวจจับบัญชีต้องสงสัย | อัตโนมัติ (ส่งเข้าห้องที่ตั้งค่าไว้) |
| สำรองข้อมูลเซิร์ฟเวอร์ | อัตโนมัติทุก 30 นาที + `/backup-now` |
| เพลง | `/play`, `/music skip|stop|pause|resume|queue|247` |
| AI แชท | `/ai-setup`, `/rules` — จำประวัติแชทต่อผู้ใช้, อ่านรูปภาพ, เตือนเมื่อผิดกฎ |
| DM แบบจำกัด | `/dm-setup`, `/dm-broadcast` (สูงสุด 100 คน/ครั้ง, 1 ข้อความ/วิ) |

### ฟีเจอร์ที่ไม่ได้ใส่ให้ (และเหตุผล)
บางอย่างที่ขอมาเป็นเครื่องมือโจมตี/สแปมผู้อื่น หรือ self-bot ที่ผิดเงื่อนไขการใช้งานของ Discord
(บัญชีจะโดนแบนถาวรถ้าใช้) จึงไม่ได้สร้างให้: ระบบยิงดิส/แบนทุกคนผ่าน token, auto-quest ด้วย user token,
ออนห้องเสียง/ปั่นสถานะด้วย user token, และดึง-เชิญสมาชิก/บอทจากเซิร์ฟเวอร์อื่นแบบอัตโนมัติ

---

## 1) เตรียม Token และตั้งค่า `.env`

1. ไปที่ https://discord.com/developers/applications → New Application
2. แท็บ **Bot** → Reset Token → คัดลอก Token มาใส่ใน `.env` (ดู `.env.example`)
3. เปิด **Privileged Gateway Intents** ทั้ง 3 ตัวให้ครบ: `PRESENCE INTENT`, `SERVER MEMBERS INTENT`, `MESSAGE CONTENT INTENT`
4. แท็บ **OAuth2 → URL Generator** → ติ๊ก `bot` และ `applications.commands` →
   สิทธิ์ที่ต้องใช้อย่างน้อย: Manage Roles, Manage Channels, Kick Members, Ban Members (ดูประวัติ),
   Manage Server (ดู invite), Moderate Members (timeout), View Audit Log, Connect/Speak (เพลง),
   Send Messages, Embed Links, Attach Files
5. คัดลอกลิงก์ที่ได้ไปเปิดในเบราว์เซอร์เพื่อเชิญบอทเข้าเซิร์ฟเวอร์
6. (ไม่บังคับแต่แนะนำ) สมัคร API Key ของผู้ให้บริการ AI ที่รองรับ OpenAI-compatible endpoint
   แล้วใส่ใน `AI_API_KEY` เพื่อเปิดใช้งานระบบ AI แชท — ถ้าไม่ใส่ ฟีเจอร์อื่นยังทำงานปกติ
   แค่ AI แชทจะตอบว่ายังไม่ได้ตั้งค่า

คัดลอก `.env.example` เป็น `.env` แล้วกรอกค่าให้ครบ (หรือใส่เป็น **Secrets/Environment Variables**
บนเว็บโฮสต์ที่คุณเลือก — แนะนำให้ใช้วิธีนี้แทนการอัปโหลดไฟล์ `.env` ขึ้นเว็บ)

---

## 2) รันแบบไม่ต้องติดตั้งอะไรเองบนเครื่อง (เลือกทางใดทางหนึ่ง)

### วิธีที่แนะนำ: Railway.app (ฟรี, มี credit ให้ทุกเดือน, ไม่หลับ, deploy จาก GitHub)
1. อัปโหลดโฟลเดอร์นี้ขึ้น GitHub repository ของคุณ (เว็บ GitHub อัปโหลดไฟล์ได้ตรงๆ ไม่ต้องลง git ในเครื่อง)
2. เข้า https://railway.app → Login ด้วย GitHub → **New Project → Deploy from GitHub repo**
3. เลือก repo นี้ → Railway จะรัน `npm install` และ `npm start` ให้อัตโนมัติ (อ่านจาก `package.json`)
4. ไปที่แท็บ **Variables** → ใส่ค่าทั้งหมดจาก `.env.example` (BOT_TOKEN, CLIENT_ID, ฯลฯ)
5. รอ build เสร็จ บอทจะออนไลน์ทันที และรันต่อเนื่อง 24/7 ตราบใดที่ credit ฟรียังไม่หมด (เพียงพอสำหรับบอทขนาดนี้ 1 ตัวต่อเดือน)

### ทางเลือกสำรอง: Replit
1. เข้า https://replit.com → Create Repl → **Import from GitHub** (หรือจะลากไฟล์โฟลเดอร์นี้ขึ้นไปก็ได้)
2. เลือก template เป็น Node.js
3. แท็บ **Secrets (ไอคอนกุญแจ)** → ใส่ค่าตัวแปรเหมือน `.env.example`
4. กด Run (ครั้งแรก Replit จะ `npm install` ให้อัตโนมัติ)
5. เปิด **Always On** (ต้องใช้ Replit Core ซึ่งมีช่วงทดลองฟรี) หรือใช้บริการ ping ภายนอกเช่น
   https://uptimerobot.com (ฟรี) ตั้งให้ ping URL หน้าเว็บของ Repl ทุก 5 นาที เพื่อกันไม่ให้โปรเจกต์หลับ
   (บอทมี mini web server ในตัวอยู่แล้วที่ path `/` สำหรับให้ UptimeRobot ping)

> หมายเหตุความจริงใจ: โฮสต์ "ฟรี 100% และรับประกันอยู่ตลอดกาล" แทบไม่มีจริงในปี 2026 — ทุกเจ้ามีโควตา
> หรือเงื่อนไขบางอย่าง Railway เป็นตัวที่คุ้มสุดสำหรับบอทขนาดนี้ในตอนนี้ครับ

---

## 3) ลงทะเบียน Slash Command (ทำครั้งแรก และทุกครั้งที่เพิ่ม/แก้คำสั่ง)

บนเว็บโฮสต์ (Railway มี "Shell" ในแท็บ settings, Replit มี Shell panel) รันคำสั่ง:

```bash
npm run deploy-commands
```

ถ้าใส่ `GUILD_ID_FOR_DEV` ไว้ คำสั่งจะอัปเดตทันทีเฉพาะเซิร์ฟเวอร์นั้น (เหมาะตอนทดสอบ)
ถ้าปล่อยว่าง จะลงแบบ global ใช้ได้ทุกเซิร์ฟเวอร์ แต่รอได้ถึง ~1 ชั่วโมงกว่า Discord จะอัปเดตให้ทุกที่

---

## 4) เริ่มใช้งานในเซิร์ฟเวอร์

1. รันคำสั่ง `/protect-setup` ครั้งเดียว (ต้องมีสิทธิ์ Administrator) — ระบบจะสร้างห้อง log,
   ยศยืนยันตัวตน, และโพสต์ปุ่มยืนยันตัวตนให้อัตโนมัติ
2. ใช้ `/ai-setup add` เลือกห้องที่อยากให้ AI ตอบแชทแบบไม่ต้องแท็ก (หรือแท็กบอทในห้องไหนก็ได้ตลอดเวลา)
3. ใช้ `/dm-setup` กำหนดห้องที่อนุญาตให้ใช้ `/dm-broadcast`
4. เข้าห้องเสียงแล้วใช้ `/play <ชื่อเพลง/ลิงก์>` และ `/music 247 mode:on` เพื่อให้บอทอยู่ห้องเสียงตลอด

---

## โครงสร้างโปรเจกต์

```
src/
  index.js            จุดเริ่มต้นของบอท
  deploy-commands.js  สคริปต์ลงทะเบียน slash command
  commands/           คำสั่งต่างๆ (ไฟล์ละ 1 คำสั่ง)
  events/             ตัวจัดการ event ของ discord.js
  features/           ระบบหลักแต่ละตัว (verification, antinuke, antispam, music, aiChat, ...)
  utils/              ของใช้ร่วม (config, logger, jsonDB, guildSettings, aiClient)
  data/               ไฟล์ฐานข้อมูล JSON ที่ระบบสร้างให้อัตโนมัติ (ห้ามลบระหว่างใช้งาน)
```

## แก้ปัญหาเบื้องต้น

- **บอทไม่ออนไลน์**: เช็คว่าใส่ `BOT_TOKEN` ถูกและเป็น token ใหม่ (reset แล้ว), เช็ค log ตอน build/run
- **สั่ง `/` แล้วไม่เจอคำสั่ง**: ยังไม่ได้รัน `npm run deploy-commands` หรือรอ global sync ไม่ครบ 1 ชม.
- **มอบยศไม่ได้/เตะไม่ได้**: ยศของบอทต้องอยู่ "สูงกว่า" ยศที่จะมอบ/เตะ ใน Server Settings → Roles
- **AI แชทไม่ตอบ**: ยังไม่ได้ใส่ `AI_API_KEY` หรือ endpoint/model ไม่ตรงกับผู้ให้บริการที่ใช้
- **เพลงไม่เล่น**: เช็คว่าบอทมีสิทธิ์ Connect/Speak ในห้องเสียง และลองชื่อเพลง/ลิงก์อื่น

# Nexia UI CUSTOM — วิธีขึ้นเว็บที่ nexiaui.nexiateam.site

Powered by NEXIA STUDIO

ไฟล์ในโฟลเดอร์นี้:

| ไฟล์ | หน้าที่ |
|---|---|
| `index.html` | ตัวเว็บทั้งหมด (editor + Build อัตโนมัติ + หน้าโหลด) |
| `logo.png` | โลโก้ (ใช้เป็นรูปตอนแชร์ลิงก์) |
| `CNAME` | บอก GitHub ว่าเว็บนี้ใช้โดเมน `nexiaui.nexiateam.site` |
| `.nojekyll` | ไม่บังคับ — ให้ GitHub เสิร์ฟไฟล์ตรง ๆ |

---

## ขั้นที่ 1 — อัปขึ้น GitHub Pages (ประมาณ 3 นาที)

1. เข้า https://github.com/new
   - Repository name: `nexia-ui` (ตั้งชื่ออะไรก็ได้)
   - เลือก **Public** (GitHub Pages ฟรีต้องเป็น Public)
   - กด **Create repository**
2. กดลิงก์ **uploading an existing file** → ลากไฟล์ทั้งหมดในโฟลเดอร์นี้มาวาง → **Commit changes**
3. ไปที่ **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main** / **(root)** → **Save**
4. ช่อง **Custom domain** ควรขึ้น `nexiaui.nexiateam.site` เอง (มาจากไฟล์ CNAME) ถ้าไม่ขึ้นให้พิมพ์ใส่แล้วกด Save

## ขั้นที่ 2 — ตั้ง DNS ใน Cloudflare

โดเมน `nexiateam.site` ซื้อที่ GoDaddy แต่ถ้า Nameservers ชี้ไป Cloudflare แล้ว
(ดูใน GoDaddy → My Products → nexiateam.site → DNS → Nameservers จะเห็น `xxx.ns.cloudflare.com`)
**ให้แก้ DNS ที่ Cloudflare อย่างเดียว ไม่ต้องแตะ GoDaddy**

1. เข้า https://dash.cloudflare.com → เลือก `nexiateam.site` → **DNS → Records → Add record**
2. กรอก:
   - Type: **CNAME**
   - Name: **nexiaui**
   - Target: **ชื่อผู้ใช้GitHub.github.io** (เช่น `nexiastudio.github.io` — ไม่ต้องใส่ชื่อ repo)
   - Proxy status: **DNS only** (เมฆสีเทา) ← สำคัญ ช่วงแรกต้องเป็นสีเทา
   - กด **Save**
3. รอ 5–30 นาที แล้วกลับไปที่ GitHub → Settings → Pages
   - จะขึ้น ✓ **DNS check successful**
   - รอใบรับรอง HTTPS (บางทีนานถึง 1 ชั่วโมง) แล้วติ๊ก **Enforce HTTPS**
4. เปิด https://nexiaui.nexiateam.site — จะเห็นหน้าโหลดโลโก้แล้วเข้าตัว editor

### อยากเปิดเมฆส้ม (Cloudflare proxy) ทีหลัง
ทำได้หลังจาก Enforce HTTPS ติดแล้วเท่านั้น และต้องตั้ง **SSL/TLS → Overview → Full** (ห้ามใช้ Flexible ไม่งั้นเว็บจะ redirect วนไม่จบ)

### กันคนอื่นแอบใช้โดเมน (แนะนำ)
GitHub → รูปโปรไฟล์ → **Settings → Pages → Add a domain** → ใส่ `nexiateam.site`
→ GitHub จะให้ค่า TXT มา → ไปเพิ่ม TXT record ใน Cloudflare ตามนั้น → กด Verify

---

## อัปเดตเว็บทีหลัง
เข้า repo → กดไฟล์ `index.html` → อัปโหลดไฟล์ใหม่ทับ (Add file → Upload files) → Commit
เว็บจะเปลี่ยนภายใน 1–2 นาที

## ระบบ Build อัตโนมัติทำงานยังไง
- ผู้ใช้ใส่ GitHub token ของ **ตัวเอง** (สิทธิ์ repo + workflow) → เว็บสร้าง repo ในบัญชีของผู้ใช้ → อัปโหลดไฟล์มอด → GitHub Actions build → ไฟล์ .jar ขึ้นที่ Releases → เว็บแสดงปุ่มดาวน์โหลด
- โทเค็นส่งตรงจากเบราว์เซอร์ไป `api.github.com` เท่านั้น ไม่ผ่านเซิร์ฟเวอร์อื่น ไม่ถูกเก็บไว้ ยกเว้นผู้ใช้ติ๊ก “จำโทเค็น” (เก็บในเบราว์เซอร์ของเขาเอง)
- ใช้ได้บนโดเมนจริงเท่านั้น ในหน้าตัวอย่างบน claude.ai จะต่อ GitHub ไม่ได้

## เครดิตในมอด
ทุกมอดที่สร้างจะมี **Powered by NEXIA STUDIO** มุมขวาล่างของหน้าเมนู วาดด้วยโค้ด (ไม่อยู่ใน layout ให้ลบ)
ข้อความถูกเข้ารหัสไว้ในคลาส `GuiStyleCache` และมีตัวตรวจ ถ้ามีคนแก้ค่า เมนูจะกลับเป็นเมนูปกติของเกม
พร้อมโลโก้และเครดิตในหน้า Mods ของ Forge

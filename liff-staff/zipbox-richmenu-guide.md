# ZIPBOX STAFF — Rich Menu Setup Guide

## Rich Menu Layout

```
┌────────────────────────────────────────────────┐
│   📋 ดูออเดอร์    │   ✅ Approve งาน           │
│   (ซ้ายบน)        │   (ขวาบน)                  │
├────────────────────────────────────────────────┤
│   📦 เช็คสต็อค    │   📊 รายงานสรุป            │
│   (ซ้ายล่าง)      │   (ขวาล่าง)                │
└────────────────────────────────────────────────┘
```

**ขนาดรูปภาพ Rich Menu:** 2500 × 1686 px (หรือ 2500 × 843 px แบบครึ่งหน้า)

---

## ขั้นตอนสร้าง Rich Menu ใน LINE Developers Console

### Step 1: สร้าง LIFF App ก่อน
1. ไปที่ LINE Developers → Zipbox STAFF Channel
2. เมนู LIFF → Add → ตั้งค่าดังนี้:
   - **Name:** Zipbox Staff Dashboard
   - **Size:** Full (แนะนำ)
   - **Endpoint URL:** `https://zipbox-staff.vercel.app` (URL Vercel ที่ deploy)
   - **Scope:** profile, openid
   - **BotPrompt:** Normal
3. กด Add → Copy **LIFF ID** ที่ได้
4. นำ LIFF ID ไปใส่ในไฟล์ `zipbox-staff-liff.html` บรรทัด:
   ```js
   const LIFF_ID = 'YOUR_LIFF_ID'; // ← ใส่ตรงนี้
   ```

---

### Step 2: สร้างรูป Rich Menu
ออกแบบรูป 2500×1686 px มี 4 ช่อง พร้อม icon และ label:

| ช่อง | Icon | ข้อความ | สี |
|------|------|---------|-----|
| บนซ้าย  | 📋 | ดูออเดอร์ | #1A1A2E |
| บนขวา   | ✅ | Approve งาน | #22C55E |
| ล่างซ้าย | 📦 | เช็คสต็อค | #3B82F6 |
| ล่างขวา  | 📊 | รายงานสรุป | #6C63FF |

---

### Step 3: ตั้งค่า Rich Menu ผ่าน LINE API (Postman หรือ curl)

#### 3.1 สร้าง Rich Menu
```bash
curl -X POST https://api.line.me/v2/bot/richmenu \
  -H "Authorization: Bearer bUtjkPPOcNvXyrMCcw/+dYEyPN1KlkuVA15I" \
  -H "Content-Type: application/json" \
  -d '{
    "size": { "width": 2500, "height": 1686 },
    "selected": true,
    "name": "Zipbox Staff Menu",
    "chatBarText": "เมนู Staff",
    "areas": [
      {
        "bounds": { "x": 0, "y": 0, "width": 1250, "height": 843 },
        "action": {
          "type": "uri",
          "uri": "https://liff.line.me/YOUR_LIFF_ID"
        }
      },
      {
        "bounds": { "x": 1250, "y": 0, "width": 1250, "height": 843 },
        "action": {
          "type": "uri",
          "uri": "https://liff.line.me/YOUR_LIFF_ID?tab=approve"
        }
      },
      {
        "bounds": { "x": 0, "y": 843, "width": 1250, "height": 843 },
        "action": {
          "type": "uri",
          "uri": "https://liff.line.me/YOUR_LIFF_ID?tab=stock"
        }
      },
      {
        "bounds": { "x": 1250, "y": 843, "width": 1250, "height": 843 },
        "action": {
          "type": "uri",
          "uri": "https://liff.line.me/YOUR_LIFF_ID?tab=summary"
        }
      }
    ]
  }'
```
→ จะได้ **richMenuId** กลับมา (เช่น `richmenu-abc123`)

#### 3.2 อัปโหลดรูป Rich Menu
```bash
curl -X POST https://api-data.line.me/v2/bot/richmenu/{richMenuId}/content \
  -H "Authorization: Bearer bUtjkPPOcNvXyrMCcw/+dYEyPN1KlkuVA15I" \
  -H "Content-Type: image/png" \
  --data-binary @zipbox-staff-richmenu.png
```

#### 3.3 ตั้งเป็น Default Rich Menu
```bash
curl -X POST https://api.line.me/v2/bot/user/all/richmenu/{richMenuId} \
  -H "Authorization: Bearer bUtjkPPOcNvXyrMCcw/+dYEyPN1KlkuVA15I"
```

---

### Step 4: Deploy Staff LIFF ขึ้น Vercel

1. สร้าง folder ใหม่ชื่อ `zipbox-staff`
2. วางไฟล์ `zipbox-staff-liff.html` → เปลี่ยนชื่อเป็น `index.html`
3. Push ขึ้น GitHub
4. ไปที่ [vercel.com](https://vercel.com) → Import Project → Deploy
5. Copy URL ที่ได้ → ใส่ใน LIFF Endpoint URL

---

## สิ่งที่ต้องเปลี่ยนใน `zipbox-staff-liff.html`

| ค่า | ที่ต้องเปลี่ยน |
|-----|--------------|
| `YOUR_LIFF_ID` | LIFF ID จาก LINE Developers |
| `YOUR_SPREADSHEET_ID` | ใน n8n Staff Workflow JSON |
| `YOUR_STOCK_SPREADSHEET_ID` | Spreadsheet ID ของไฟล์สต็อคเดิม |
| Domain `gigabox.app.n8n.cloud` | ตรงอยู่แล้ว ไม่ต้องเปลี่ยน |

---

## n8n Staff Workflow — Endpoints ที่ต้องใช้

| Endpoint | Method | ทำอะไร |
|----------|--------|--------|
| `/webhook/zipbox-staff-orders` | GET | ดึงรายการออเดอร์ทั้งหมด |
| `/webhook/zipbox-staff-update-status` | POST | อัปเดตสถานะออเดอร์ |
| `/webhook/zipbox-staff-stock` | GET | ดึงข้อมูลสต็อค |

**ไฟล์ที่ต้อง Import ใน n8n:** `zipbox-staff-workflow.json`

---

## Stock Sheet — Format ที่ต้องการ

หากสต็อคอยู่ใน Google Sheets อื่น ต้องมี columns:

| name | type | size | qty | min |
|------|------|------|-----|-----|
| กล่องลูกฟูก A4 | กล่องลูกฟูก | A4 | 850 | 200 |
| กล่องแข็ง M | กล่องแข็ง | M | 120 | 100 |

- **name** = ชื่อสินค้าแบบเต็ม
- **qty** = จำนวนที่มีอยู่ตอนนี้
- **min** = จำนวนขั้นต่ำ (ถ้าต่ำกว่านี้จะแสดงสีแดง)

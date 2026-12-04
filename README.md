# BIQDADDY News · บอทข่าวเช้าใน LINE

ให้บอทส่งพาดหัวข่าวเข้ากลุ่ม LINE หรือแชตส่วนตัวทุกเช้า **08:30 น. เวลาไทย** เปิดข้อความเดียว ปัดเลือก SEO / Search / AI แล้วแตะพาดหัวเพื่ออ่านจากเว็บต้นทาง

**[ดาวน์โหลดไฟล์บอท](https://github.com/biqdaddy-dev/line-news-bot/releases/latest/download/line-news-bot.mjs)** · [เปิดอ่านโค้ดบน GitHub](./line-news-bot.mjs)

- [ดูภาพประกอบการตั้งค่า LINE และ Cloudflare](./docs/setup-visual-guide.md)
- [ตั้งรูปโปรไฟล์ รูปปก และรูปแบบการ์ดข่าว LINE](./docs/line-appearance.md)
- [ตั้งให้เพจ Facebook ส่งลิงก์ทาง Messenger เมื่อมีคนคอมเมนต์](./docs/facebook-messenger.md)
- [ตัวโพสต์และคอมเมนต์แรกพร้อมคัดลอก](./docs/facebook-copy.md)

เตรียมบัญชี LINE และบัญชี Cloudflare ของตัวเอง ทำผ่านเบราว์เซอร์บนคอมได้ทั้งหมด เมื่อเสร็จแล้ว Cloudflare จะรันบอทให้แม้ปิดคอม

### 1. สร้างบัญชี LINE ให้บอท

1. เข้า [LINE Official Account Manager](https://manager.line.biz/) แล้วเลือก **บัญชี → สร้างใหม่** กรอกข้อมูลบัญชี อ่านข้อกำหนด แล้วกด **ตกลง** ในหน้า **ตรวจสอบรายละเอียด** ให้ตรวจข้อมูลและกด **เสร็จสิ้น** เมื่อขึ้นว่า **สร้าง LINE ออฟฟิเชียลแอคเคาท์แล้ว** ให้กด **ไป LINE Official Account Manager** [ดูภาพการสร้างบัญชี](./docs/setup-visual-guide.md#สร้างบัญชี-line-oa)
2. เปิดบัญชีใหม่แล้วผ่านหน้าต้อนรับ หากต้องการใส่รูป ให้เปิด **โปรไฟล์ธุรกิจ → ตั้งค่าข้อมูลโปรไฟล์** แล้วอัปโหลดที่ **รูปโปรไฟล์** และ **รูปพื้นหลัง** [ดูภาพและวิธีใส่รูป](./docs/line-appearance.md#ตั้งรูปโปรไฟล์และปกของ-line-official-account)
3. เข้า **ตั้งค่า → Messaging API → ใช้ Messaging API** เลือกโพรไวเดอร์ของคุณ แล้วอ่านข้อกำหนดและกด **ยอมรับ** สำหรับบัญชีสาธิต ช่อง URL นโยบายและข้อกำหนดของโพรไวเดอร์ในหน้าถัดไปเว้นว่างได้ ให้กด **ตกลง** จากนั้นตรวจชื่อบัญชีและโพรไวเดอร์ในหน้าสุดท้ายก่อนกด **ตกลง** อีกครั้ง [ดูภาพขั้นเปิด Messaging API](./docs/setup-visual-guide.md#เปิด-messaging-api)

### 2. วางโค้ดบน Cloudflare

1. เข้า [Cloudflare Dashboard](https://dash.cloudflare.com/) เลือก **Compute → Workers & Pages → Create application → Start with Hello World!** ตั้งชื่อแล้วกด **Deploy**
2. เปิด Worker ที่เพิ่งสร้าง กด **Edit code**
3. เปิดไฟล์ `line-news-bot.mjs` ที่ดาวน์โหลดด้วยโปรแกรมอ่านข้อความ เช่น Notepad หรือเปิดไฟล์บน GitHub แล้วกด **Copy raw file** คัดลอกโค้ดทั้งหมดไปวางแทนโค้ดเดิมใน Worker แล้วกด **Deploy** อีกครั้ง
4. คัดลอก URL ของ Worker ที่ลงท้ายด้วย `workers.dev` เก็บไว้ใช้ในข้อ 4

### 3. เชื่อมบัญชี LINE กับ Worker

เปิด [LINE Developers Console](https://developers.line.biz/console/) เลือก **Provider → ช่องของบอท** แล้วเปิด Cloudflare อีกแท็บ ไปที่ **Worker ของเรา → Settings → Runtime variables and secrets → Add variable** เลือก **Production** ติ๊ก **Secret** แล้วใส่ชื่อและค่าตามนี้

| ช่อง Key ใน Cloudflare | สิ่งที่ต้องคัดลอกมาวางในช่อง Value |
| --- | --- |
| `LINE_SECRET` | LINE แท็บ **Basic settings → Channel secret** |
| `LINE_TOKEN` | LINE แท็บ **Messaging API → Channel access token (long-lived) → Issue** แล้วคัดลอก token |

เพิ่มแต่ละรายการแล้วกด **Add variable and deploy** หรือ **Add N variables and deploy** ตามจำนวนที่เพิ่ม เก็บค่าคีย์จริงทั้งสองไว้ใน Cloudflare เท่านั้น

[ภาพที่ 1 และ 2 · จุดคัดลอกคีย์ LINE และช่องกรอกใน Cloudflare](./docs/setup-visual-guide.md#คีย์-line-และ-secrets)

### 4. ใส่ Webhook แล้วเลือกแชตที่จะรับข่าว

1. ใน LINE Developers Console เปิดแท็บ **Messaging API → Webhook URL → Edit**
2. วาง URL จริงจากข้อ 2 แล้วเติม `/webhook` ต่อท้าย ตัวอย่างเช่น `https://my-news.example.workers.dev/webhook` กด **Update → Verify** เมื่อขึ้น **Success** ให้เปิด **Use webhook**
3. สแกน QR ของบอทในแท็บ **Messaging API** เพื่อเพิ่มเพื่อน เลือกปลายทางหนึ่งห้องต่อ Worker
   - **รับในแชตส่วนตัว** เปิดแชตกับบอทแล้วพิมพ์ **รหัสห้อง**
   - **รับในกลุ่ม** เปิด **Allow bot to join group chats** ในแท็บเดียวกัน เชิญบอทเข้ากลุ่มแล้วพิมพ์ **รหัสห้อง** ในกลุ่มนั้น LINE อนุญาตให้มีกลุ่มละหนึ่ง Official Account
4. คัดลอกเฉพาะรหัสที่บอทตอบ กลับไป **Runtime variables and secrets → Add variable** ตั้ง **Key** เป็น `TARGET_ID` วางรหัสใน **Value** ติ๊ก **Secret** แล้วกด **Add variable and deploy** ตามที่หน้าจอแสดง
5. พิมพ์ **ข่าววันนี้** ในแชตเดิม ถ้าเห็นการ์ด 3 หมวด ลองแตะหัวข่าวเพื่อเปิดบทความต้นทาง
6. ถ้า LINE ส่งข้อความตอบกลับทั่วไปมาคู่กับการ์ด ให้ไปที่ **LINE Official Account Manager → ตั้งค่า → ตั้งค่าการตอบกลับ** แล้วปิด **ข้อความตอบกลับอัตโนมัติ** โดยเปิด **Webhook** ไว้

[ภาพที่ 3 · ช่อง Webhook URL และปุ่ม Verify](./docs/setup-visual-guide.md#webhook-และห้องรับข่าว)

### 5. ตั้งเวลาส่งทุกเช้า

ใน Cloudflare เปิด **Worker ของเรา → Settings → Trigger events → Cron triggers → Add** เลือกแท็บ **Cron expression** ใส่ `30 1 * * *` แล้วกด **Add** เวลานี้คือ 01:30 UTC หรือ **08:30 น. เวลาไทย** การตั้งเวลาใหม่อาจใช้เวลาถึง 15 นาทีจึงมีผล

[ภาพที่ 4 และ 5 · ช่อง Cron และตัวอย่างการ์ดข่าว](./docs/setup-visual-guide.md#เวลาส่งและตัวอย่างข้อความ)

### อยากเปลี่ยนเว็บที่อ่าน

เปิด **Edit code** แล้วดูรายการ `feeds` ที่ต้นไฟล์ ตัวอย่างมี Search Engine Journal, Google Search Blog และ Hugging Face ถ้าจะเพิ่มเว็บ ให้คัดลอกแถวเดิม ใส่ชื่อเว็บใน `name` ใส่ลิงก์ **RSS หรือ Atom** ใน `url` เลือก `category` เป็น `SEO`, `Search` หรือ `AI` แล้วกด **Deploy**

บอทอ่านฟีดตอนถึงเวลาส่งหรือเมื่อพิมพ์ **ข่าววันนี้** เลือกพาดหัวที่มีวันเผยแพร่หรือวันที่อัปเดตใน 24 ชั่วโมงล่าสุด เรียงใหม่ก่อน การ์ดหนึ่งใบมีได้สูงสุด 8 ข่าว หมวดที่มีข่าวมากจะขึ้นใบต่อ เช่น **ข่าว SEO 1/2** ใต้พาดหัวมีไอคอนของเว็บไซต์ ชื่อแหล่ง และเวลาไทย หมวดที่ยังไม่มีข่าวจะแสดงข้อความแจ้งในหมวดนั้น

### ถ้าติดตรงไหน

- **Verify ไม่ผ่าน** ตรวจ URL ให้ลงท้ายด้วย `/webhook` ตรวจว่า `LINE_SECRET` มาจากช่อง LINE ที่กำลังตั้งค่า แล้วกด **Deploy** ใน Cloudflare ก่อนกด **Verify** อีกครั้ง
- **พิมพ์ “รหัสห้อง” แล้วเงียบ** ตรวจว่าเปิด **Use webhook** และใส่ `LINE_TOKEN` แล้ว คำสั่งนี้ใช้ตอนที่ยังไม่ได้ตั้ง `TARGET_ID` หากต้องการเปลี่ยนห้อง ให้ลบ `TARGET_ID` จาก Worker กด **Deploy** แล้วทำข้อ 4 ซ้ำในห้องใหม่
- **สั่ง “ข่าววันนี้” ได้ แต่ข่าวเช้าไม่มา** ตรวจตารางเวลาใน **Cron Triggers** และโควตาส่งข้อความของ LINE OA การตอบในแชตกับการส่งตามเวลาใช้คนละวิธี

คู่มือทางการของ [LINE Messaging API](https://developers.line.biz/en/docs/messaging-api/building-bot/), [Cloudflare Secrets](https://developers.cloudflare.com/workers/configuration/secrets/) และ [Cloudflare Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/)

หากแจกไฟล์ต่อ ให้เก็บข้อความสิทธิ์ของไลบรารีอ่าน XML ที่อยู่ในไฟล์ไว้ด้วย

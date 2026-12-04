# ดูช่องที่ต้องกรอกใน LINE และ Cloudflare

หน้านี้ใช้ภาพจำลองที่อิงชื่อเมนูในคู่มือทางการ ค่าที่แสดงเป็นค่าตัวอย่างทั้งหมด เปิดเทียบกับ [คู่มือติดตั้งฉบับเต็ม](../README.md) แล้วใช้ข้อมูลจากบัญชีและ Worker ของคุณเอง

## คีย์ LINE และ Secrets

**1. คัดลอก Channel secret และ Channel access token** จากช่องของบอทใน LINE Developers Console ค่าทั้งสองอยู่คนละแท็บ เก็บค่าจริงไว้ในช่อง Secret ของ Cloudflare  
[คู่มือ LINE Developers](https://developers.line.biz/en/docs/messaging-api/building-bot/)

![LINE Developers ตัวอย่างตำแหน่ง Channel secret ใน Basic settings และ Channel access token ใน Messaging API](./images/01-line-channel-keys.png)

**2. เพิ่มค่าที่ Cloudflare** เปิด Worker → **Settings → Variables and Secrets → Add** เลือกชนิด **Secret** เพิ่ม `LINE_SECRET` และ `LINE_TOKEN` จากนั้นกด **Deploy** ส่วน `TARGET_ID` ให้เพิ่มหลังบอทตอบรหัสห้องในขั้นถัดไป  
[คู่มือ Cloudflare Secrets](https://developers.cloudflare.com/workers/configuration/secrets/#via-the-dashboard)

![Cloudflare ตัวอย่างการกรอก Type เป็น Secret, Variable name เป็น LINE_SECRET และ Value เป็นค่าจาก LINE](./images/02-cloudflare-worker-secrets.png)

## Webhook และห้องรับข่าว

**3. วาง URL ของ Worker ตามด้วย `/webhook`** ใน LINE Developers Console → **Messaging API → Webhook URL → Edit** แล้วกด **Update → Verify** เมื่อขึ้น **Success** ให้เปิด **Use webhook** ถ้าจะใช้กับกลุ่ม ให้เปิด **Allow bot to join group chats** แล้วเชิญ OA เข้ากลุ่ม  
[คู่มือตั้ง Webhook](https://developers.line.biz/en/docs/messaging-api/building-bot/) · [คู่มือเพิ่ม LINE OA เข้ากลุ่ม](https://developers.line.biz/en/docs/messaging-api/group-chats/)

![LINE ตัวอย่างช่อง Webhook URL ที่ลงท้ายด้วย /webhook, ปุ่ม Verify และสวิตช์ Use webhook](./images/03-line-webhook.png)

พิมพ์ **รหัสห้อง** ในแชตที่ต้องการรับข่าว นำรหัสที่บอทตอบไปเพิ่มเป็น Secret ชื่อ `TARGET_ID` ใน Cloudflare กด **Deploy** แล้วพิมพ์ **ข่าววันนี้** ในแชตเดิมเพื่อทดลองดูการ์ด

## เวลาส่งและตัวอย่างข้อความ

**4. ตั้งเวลา 08:30 น. เวลาไทย** เปิด Worker → **Settings → Triggers → Cron Triggers** แล้วเพิ่ม `30 1 * * *` ซึ่งตรงกับ 01:30 UTC  
[คู่มือ Cloudflare Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/#via-the-dashboard)

![Cloudflare ตัวอย่างการใส่ Cron expression 30 1 * * * เพื่อส่งเวลา 08:30 น. ตามเวลาไทย](./images/04-cloudflare-cron.png)

**5. ลองเปิดข่าวจากการ์ด** หลังพิมพ์ **ข่าววันนี้** ให้ปัดดูหมวด SEO, Search และ AI แล้วแตะพาดหัวเพื่อเปิดหน้าเว็บต้นทาง ภาพตัวอย่างด้านล่างใช้พาดหัวสมมติ

![ตัวอย่าง Flex Message แบบ Carousel มีการ์ด SEO สีเขียว Search สีน้ำเงิน และ AI สีม่วง](./images/05-line-flex-example.png)

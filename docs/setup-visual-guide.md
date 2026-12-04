# ดูช่องที่ต้องกรอกใน LINE และ Cloudflare

เปิดหน้านี้เทียบกับ [คู่มือติดตั้งฉบับเต็ม](../README.md) แล้วใช้ข้อมูลจากบัญชีและ Worker ของคุณเอง ภาพขั้นตอนติดตั้งมาจาก LINE Official Account Manager, LINE Developers Console และ Cloudflare เมื่อ 4 ธ.ค. 2569 โดยใช้บัญชีและ Worker สาธิต ภาพตัดเฉพาะส่วนที่ต้องใช้และปิดข้อมูลบัญชีหรือคีย์ในจุดที่จำเป็น

## สร้างบัญชี LINE OA

1. เข้า **LINE Official Account Manager → บัญชี → สร้างใหม่**
2. ใส่ **ชื่อบัญชี**, **อีเมล**, **ประเทศที่ตั้งบริษัท & ธุรกิจ**, **ชื่อบริษัท/ธุรกิจ** และ **ประเภทธุรกิจ** ให้ตรงกับบัญชีของคุณ
3. อ่านข้อกำหนดการใช้บริการ แล้วกด **ตกลง** เพื่อไปหน้า **ตรวจสอบรายละเอียด**
4. ตรวจข้อมูล แล้วกด **เสร็จสิ้น** เมื่อ LINE แจ้งว่าสร้างบัญชีแล้ว ให้กด **ไป LINE Official Account Manager**
5. เปิดบัญชีที่เพิ่งสร้าง หาก LINE แสดง **ข้อตกลงเกี่ยวกับการใช้ข้อมูล** ให้ตรวจและยอมรับก่อนเข้าแดชบอร์ด

![ภาพหน้าจอจริงของแบบฟอร์มสร้าง LINE Official Account แสดงช่องชื่อบัญชี ประเทศ และประเภทธุรกิจ โดยเว้นช่องอีเมล](./images/line-create-account.jpg)

ที่ด้านล่างของฟอร์ม กด **ตกลง** หลังอ่านข้อกำหนด

![ภาพหน้าจอจริงของปุ่มตกลงใต้ข้อกำหนดการใช้บริการ LINE Official Account ก่อนยืนยันสร้างบัญชี](./images/line-create-confirmation.jpg)

![ภาพหน้าจอจริงของหน้าตรวจสอบรายละเอียดและปุ่มเสร็จสิ้น โดยปิดทับข้อมูลในช่องกรอก](./images/line-review-and-finish.jpg)

![ภาพหน้าจอจริงหลังสร้างบัญชีสำเร็จ แสดงปุ่มไป LINE Official Account Manager](./images/line-account-created.jpg)

## หน้าต้อนรับและรูปบัญชี

ในหน้า **ยินดีต้อนรับ (1/2)** กด **ต่อไป** หน้า **เริ่มด้วยการเพิ่มเพื่อน (2/2)** เลือก **ไปหน้าหลัก** เพื่อไปตั้งค่าก่อน คุณเพิ่มบอทเป็นเพื่อนได้ภายหลังเพื่อทดลองส่งข้อความ

![หน้าต้อนรับ LINE Official Account Manager และปุ่มต่อไป](./images/line-welcome-first.jpg)

![หน้าเริ่มด้วยการเพิ่มเพื่อนและปุ่มไปหน้าหลัก](./images/line-welcome-add-friends.jpg)

หากต้องการใส่รูปบัญชี ให้เข้าที่ **โปรไฟล์ธุรกิจ → ตั้งค่าข้อมูลโปรไฟล์** ดู [ภาพจริงของช่องรูปโปรไฟล์และรูปพื้นหลัง](./line-appearance.md#ตั้งรูปโปรไฟล์และปกของ-line-official-account)

## เปิด Messaging API

เปิด **ตั้งค่า → Messaging API** ถ้าสถานะแสดง **ไม่ใช้งาน** ให้กด **ใช้ Messaging API** เลือกโพรไวเดอร์ที่ดูแลช่องของคุณ อ่านข้อกำหนดแล้วกด **ยอมรับ**

![ตำแหน่งเมนู Messaging API ที่ไซด์บาร์ซ้าย ใต้ตั้งค่า](./images/line-manager-messaging-sidebar.jpg)

![หน้าตั้งค่า Messaging API ของ LINE Official Account Manager ก่อนเปิดใช้งาน](./images/line-manager-enable-messaging.jpg)

![ภาพตัดเฉพาะชื่อโพรไวเดอร์ตัวอย่าง BIQDADDY และปุ่มยอมรับ](./images/line-manager-provider.jpg)

หน้าถัดไปคือ **นโยบายความเป็นส่วนตัวและข้อกำหนดการใช้บริการ** ในบัญชีสาธิต เว้นว่างทั้งสองช่องได้ เพราะ LINE ระบุว่า **ไม่ระบุก็ได้** แล้วกด **ตกลง**

![หน้า URL นโยบายความเป็นส่วนตัวและข้อกำหนดการใช้บริการที่เว้นว่างทั้งสองช่อง](./images/line-messaging-policy.jpg)

ตรวจ **ชื่อบัญชี** และ **ชื่อโพรไวเดอร์** ที่กล่องยืนยัน แล้วกด **ตกลง** อีกครั้ง LINE แจ้งว่าหลังเชื่อมแล้วจะเปลี่ยนโพรไวเดอร์หรือยกเลิกการเชื่อมต่อไม่ได้

![กล่องยืนยันใช้ Messaging API แสดงบัญชี Demo และโพรไวเดอร์ BIQDADDY](./images/line-messaging-provider-confirm.jpg)

เมื่อสถานะเปลี่ยนเป็น **กำลังใช้งาน** ให้เปิด **LINE Developers Console** แล้วเข้าช่องที่ตรงกับบัญชีของคุณ

![สถานะ Messaging API กำลังใช้งานใน LINE Official Account Manager](./images/line-manager-messaging-active.jpg)

## สร้าง Worker

ใน Cloudflare เปิด **Compute → Workers & Pages → Create application → Start with Hello World!** ตั้งชื่อในช่อง **Worker name** แล้วกด **Deploy** จากนั้นเข้า Worker ที่สร้างแล้วกด **Edit code** เพื่อวางไฟล์บอท

![ภาพหน้าจอ Cloudflare จริง หน้า Deploy Hello World แสดงช่อง Worker name และปุ่ม Deploy โดยปิดส่วนชื่อบัญชี](./images/cloudflare-create-worker.jpg)

## คีย์ LINE และ Secrets

**1. คัดลอก Channel secret และ Channel access token** จากช่องของบอทใน LINE Developers Console เปิด **Basic settings → Channel secret** สำหรับ `LINE_SECRET` และ **Messaging API → Channel access token (long-lived) → Issue** สำหรับ `LINE_TOKEN` เก็บค่าจริงไว้ในช่อง Secret ของ Cloudflare  
[คู่มือ LINE Developers](https://developers.line.biz/en/docs/messaging-api/building-bot/)

![หน้าช่อง BIQDADDY News Demo ใน LINE Developers Console](./images/line-dev-demo-channel.jpg)

![ตำแหน่งแท็บ Basic settings และ Messaging API ใน LINE Developers Console](./images/line-dev-channel-tabs.jpg)

![แถว Channel secret ในแท็บ Basic settings โดยปิดทับค่าจริง](./images/line-dev-channel-secret.jpg)

![ตำแหน่งปุ่ม Issue ใต้ Channel access token แบบ long-lived ก่อนออกคีย์](./images/line-dev-token-issue.jpg)

**2. เพิ่มค่าที่ Cloudflare** เปิด Worker → **Settings → Runtime variables and secrets → Add variable** เลือก **Production** ใส่ชื่อใน **Key** และคีย์จริงใน **Value** แล้วติ๊ก **Secret** ทำสำหรับ `LINE_SECRET` และ `LINE_TOKEN` จากนั้นกด **Add variable and deploy** ตามที่หน้าจอแสดง ส่วน `TARGET_ID` ให้เพิ่มหลังบอทตอบรหัสห้องในขั้นถัดไป  
[คู่มือ Cloudflare Secrets](https://developers.cloudflare.com/workers/configuration/secrets/#via-the-dashboard)

![ภาพหน้าจอ Cloudflare จริง แสดงช่อง Key เป็น LINE_SECRET และติ๊ก Secret โดยเว้นช่อง Value ไว้](./images/cloudflare-add-secret.jpg)

ถ้าหาตำแหน่งไม่เจอ ให้ใช้เมนูด้านขวาของหน้า **Settings** แล้วเลือก **Variables and secrets**

![เมนูด้านขวาของหน้า Settings ใน Cloudflare แสดง Variables and secrets และ Trigger events](./images/cf-settings-nav.jpg)

หลัง Deploy ให้เช็กว่าทั้งสองแถวแสดงประเภท **Secret** และค่าเป็น **Value encrypted**

![ตาราง Cloudflare แสดง LINE_SECRET และ LINE_TOKEN ในสถานะ Value encrypted](./images/cf-demo-encrypted-secrets.jpg)

## Webhook และห้องรับข่าว

**3. วาง URL ของ Worker ตามด้วย `/webhook`** ใน LINE Developers Console → **Messaging API → Webhook URL → Edit** แล้วกด **Update → Verify** เมื่อขึ้น **Success** ให้เปิด **Use webhook** ถ้าจะใช้กับกลุ่ม ให้เปิด **Allow bot to join group chats** แล้วเชิญ OA เข้ากลุ่ม  
[คู่มือตั้ง Webhook](https://developers.line.biz/en/docs/messaging-api/building-bot/) · [คู่มือเพิ่ม LINE OA เข้ากลุ่ม](https://developers.line.biz/en/docs/messaging-api/group-chats/)

![ช่อง Webhook URL ที่เปิดด้วยปุ่ม Edit และปุ่ม Update ใต้ช่องกรอก](./images/line-webhook-edit-empty.jpg)

![ผลการทดสอบ Webhook ใน LINE Developers แสดง Success และปุ่ม OK](./images/line-webhook-verify-success.jpg)

![สวิตช์ Use webhook เป็นสีเขียวหลังเปิดใช้งาน](./images/line-webhook-enabled.jpg)

พิมพ์ **รหัสห้อง** ในแชตที่ต้องการรับข่าว นำรหัสที่บอทตอบไปเพิ่มเป็น Secret ชื่อ `TARGET_ID` ใน Cloudflare กด **Add variable and deploy** แล้วพิมพ์ **ข่าววันนี้** ในแชตเดิมเพื่อทดลองดูการ์ด

![ตาราง Cloudflare หลังเพิ่ม TARGET_ID เป็น Secret และแสดงว่า Value encrypted](./images/cf-demo-target-encrypted.jpg)

ถ้า LINE ส่งข้อความตอบกลับทั่วไปมาคู่กับการ์ด เข้า **LINE Official Account Manager → ตั้งค่า → ตั้งค่าการตอบกลับ** แล้วปิด **ข้อความตอบกลับอัตโนมัติ** โดยเปิด **Webhook** ไว้

![หน้า LINE Official Account Manager ที่เปิด Webhook และปิดข้อความตอบกลับอัตโนมัติ มีตำแหน่งเมนูด้านซ้าย](./images/line-manager-auto-reply-off.jpg)

## เวลาส่งและตัวอย่างข้อความ

**4. ตั้งเวลา 08:30 น. เวลาไทย** เปิด Worker → **Settings → Trigger events → Cron triggers → Add** เลือกแท็บ **Cron expression** ใส่ `30 1 * * *` ซึ่งตรงกับ 01:30 UTC แล้วกด **Add**  
[คู่มือ Cloudflare Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/#via-the-dashboard)

![ภาพหน้าจอ Cloudflare จริง แสดง Cron expression 30 1 * * * และเวลา UTC รอบถัดไป](./images/cloudflare-cron-expression.jpg)

**5. ลองเปิดข่าวจากการ์ด** หลังพิมพ์ **ข่าววันนี้** ให้ปัดดูหมวด SEO, Search และ AI แล้วแตะพาดหัวเพื่อเปิดหน้าเว็บต้นทาง ภาพด้านล่างตัดจากแชต BIQDADDY News Demo หลังบอทตอบจริง รอบนี้หมวด Search ไม่มีข่าวใหม่ใน 24 ชั่วโมง

![การ์ดจริงจาก LINE ของ BIQDADDY News Demo แยกหมวด SEO, Search และ AI มีไอคอนเว็บ ชื่อแหล่ง เวลา และเส้นคั่นระหว่างข่าว](./images/line-live-carousel.png)

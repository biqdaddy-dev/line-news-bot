# BIQDADDY News · ทำบอทข่าวเช้าบน LINE

ติดตามเว็บที่คุณสนใจผ่านบอท LINE ทุกเช้า **08:30 น. เวลาไทย** จะเป็นกีฬา วิทยาศาสตร์ ท่องเที่ยว หรือหัวข้ออื่นก็ได้ ขอให้เว็บมีฟีด **RSS หรือ Atom** ส่งเข้ากลุ่มหรือแชตส่วนตัว แล้วปัดเลือกหมวดและแตะพาดหัวเพื่ออ่านต่อได้เลย

ไฟล์บอทตั้งตัวอย่าง **SEO / Search / AI** และมีฟีด Search Engine Journal, Google Search Blog และ Hugging Face ให้ลองก่อน คุณเปลี่ยนเว็บและชื่อหมวดได้เอง

**[ดาวน์โหลดไฟล์บอท](https://github.com/biqdaddy-dev/line-news-bot/releases/latest/download/line-news-bot.mjs)** · [ดูโค้ด](./line-news-bot.mjs)

[ค่าใช้จ่าย](#ค่าใช้จ่ายและบัตร) · [เริ่มติดตั้ง](#1-สร้างบัญชี-line-oa) · [ดูการ์ดจริง](#6-เลือกแชตและทดสอบ) · [เพิ่มหรือเปลี่ยนเว็บข่าว](#เพิ่มเว็บข่าวของคุณ) · [แก้ปัญหา](#ถ้าติดตรงไหน)

## ค่าใช้จ่ายและบัตร

**เริ่มได้ฟรีและไม่ต้องใส่บัตร** สำหรับการสร้าง LINE OA แบบฟรี เปิด Messaging API ตั้ง Webhook และสร้าง Worker ด้วย **Workers Free** ตามขั้นตอนนี้ ใช้ URL `workers.dev` ที่ Cloudflare ให้มาได้เลย

- **LINE OA ไทย** แผนฟรีมีโควตาส่งข้อความ **300 ข้อความต่อเดือน** ข่าวที่ส่งตามเวลานับตามจำนวนคนที่ได้รับ เช่น ส่งวันละครั้งเข้ากลุ่มที่มีคนรับ 5 คน เป็นประมาณ 150 ข้อความในเดือน 30 วัน คำสั่ง **รหัสห้อง** และ **ข่าววันนี้** เป็นข้อความตอบกลับผ่าน Reply API ซึ่งไม่นับรวมใน 300 ข้อความนี้ [แพ็กเกจ LINE OA ไทย](https://lineforbusiness.com/th/service/line-oa-features) · [วิธีนับข้อความ](https://developers.line.biz/en/docs/messaging-api/pricing/)
- **Cloudflare Workers Free** รองรับ Webhook และตั้ง Cron ได้ มีโควตา **100,000 คำขอต่อวัน** และ **5 Cron Triggers ต่อบัญชี** พร้อมเพดานการประมวลผลของแผนฟรี [Workers Free และการสมัคร](https://www.cloudflare.com/products/workers/) · [ข้อจำกัด Workers](https://developers.cloudflare.com/workers/platform/limits/)
- **ตั้งแต่ 1 ก.พ. 2570** LINE ไทยประกาศปรับการใช้ Reply API เป็นแบบผ่าน Agency Partner พร้อมโควตาตอบฟรี **25,000 ข้อความต่อเดือน** โปรดตรวจรายละเอียดการลงทะเบียนจากประกาศก่อนใช้งานหลังวันดังกล่าว [ประกาศ LINE ไทย](https://lineforbusiness.com/th/news/20261030)

ใช้เบราว์เซอร์บนคอมเพื่อตั้งค่า ส่วนตอนทดสอบใช้แอป LINE บนมือถือหรือคอมก็ได้ ภาพประกอบมาจาก Demo ที่ทดสอบจริงและปิดข้อมูลสำคัญไว้

## 1. สร้างบัญชี LINE OA

1. เข้า [LINE Official Account Manager](https://manager.line.biz/) แล้วเลือก **บัญชี → สร้างใหม่** ลงชื่อเข้าใช้หรือสร้าง **LINE Business ID** หากระบบถาม ถ้ามีให้เลือกประเภทบัญชี ให้เลือก **บัญชีทั่วไป**
2. กรอก **ชื่อบัญชี**, **อีเมล**, **ประเทศที่ตั้งบริษัท & ธุรกิจ** และ **ประเภทธุรกิจ** ช่องที่มีจุดสีเขียวเป็นช่องบังคับ ให้ใช้อีเมลที่คุณเข้าถึงได้ ในภาพช่องอีเมลว่างเพื่อปิดข้อมูลส่วนตัว

   ![แบบฟอร์มสร้าง LINE OA แสดงจุดสีเขียวข้างอีเมลที่บังคับกรอก](./docs/images/line-create-account.jpg)

3. อ่านข้อกำหนดแล้วกด **ตกลง** ในหน้า **ตรวจสอบรายละเอียด** ตรวจข้อมูลแล้วกด **เสร็จสิ้น** เมื่อสร้างสำเร็จ กด **ไป LINE Official Account Manager**
4. หากพบหน้า **ข้อตกลงเกี่ยวกับการใช้ข้อมูล** ให้อ่านและยอมรับเพื่อไปต่อ ในหน้า **ยินดีต้อนรับ** กด **ต่อไป** แล้วกด **ไปหน้าหลัก** ในหน้าเพิ่มเพื่อน

<details>
<summary>ภาพข้อ 3–4 · ยืนยันการสร้างและผ่านหน้าต้อนรับ</summary>

![ปุ่มตกลงหลังข้อกำหนดการใช้บริการ](./docs/images/line-create-confirmation.jpg)

![หน้าตรวจสอบรายละเอียดและปุ่มเสร็จสิ้น](./docs/images/line-review-and-finish.jpg)

![หน้าสร้างสำเร็จและปุ่มไป LINE Official Account Manager](./docs/images/line-account-created.jpg)

![หน้าต้อนรับและปุ่มต่อไป](./docs/images/line-welcome-first.jpg)

![หน้าเพิ่มเพื่อนและปุ่มไปหน้าหลัก](./docs/images/line-welcome-add-friends.jpg)

</details>

### ตั้งรูปโปรไฟล์และรูปพื้นหลัง

ใน LINE Official Account Manager เลือก **โปรไฟล์ธุรกิจ → ตั้งค่าข้อมูลโปรไฟล์** แล้วอัปโหลด **รูปโปรไฟล์** และ **รูปพื้นหลัง** ดูตำแหน่งครอปก่อนยืนยัน

<details>
<summary>ภาพเมนูและช่องอัปโหลดทั้งสองรูป</summary>

![เมนูโปรไฟล์ธุรกิจบนแถบเมนู](./docs/images/line-manager-profile-menu.jpg)

![รูปโปรไฟล์ของบัญชีสาธิตหลังอัปโหลด](./docs/images/line-demo-profile-photo.jpg)

![รูปพื้นหลังของบัญชีสาธิตหลังอัปโหลด](./docs/images/line-demo-profile-cover.jpg)

</details>

## 2. เปิด Messaging API

1. ใน LINE Official Account Manager เปิด **ตั้งค่า → Messaging API** เมื่อขึ้น **ไม่ใช้งาน** ให้กด **ใช้ Messaging API**

   ![ตำแหน่งเมนู Messaging API ในไซด์บาร์ตั้งค่า](./docs/images/line-manager-messaging-sidebar.jpg)

2. เลือกหรือสร้าง **โพรไวเดอร์** ที่จะดูแลบอท อ่านข้อกำหนด แล้วกด **ยอมรับ**
3. หน้าถัดไปมีช่อง URL **นโยบายความเป็นส่วนตัว** และ **ข้อกำหนดการใช้บริการ** ของโพรไวเดอร์ ทั้งสองช่องมีป้าย **ไม่ระบุก็ได้** ในบัญชีสาธิตจึงกด **ตกลง** ได้โดยเว้นว่าง
4. ตรวจชื่อบัญชีและโพรไวเดอร์ในกล่องยืนยัน แล้วกด **ตกลง** เมื่อสถานะขึ้น **กำลังใช้งาน** จึงไปขั้นถัดไป เลือกโพรไวเดอร์ให้ตรงกับบัญชีตั้งแต่แรก เพราะ LINE ไม่ให้เปลี่ยนหลังเชื่อมแล้ว [เอกสาร LINE Developers](https://developers.line.biz/en/docs/messaging-api/getting-started/)

<details>
<summary>ภาพข้อ 1–4 · เปิดใช้งาน เลือกโพรไวเดอร์ และตรวจสถานะ</summary>

![ปุ่มใช้ Messaging API เมื่อสถานะยังไม่ใช้งาน](./docs/images/line-manager-enable-messaging.jpg)

![หน้าเลือกโพรไวเดอร์และปุ่มยอมรับ](./docs/images/line-manager-provider.jpg)

![ช่อง URL นโยบายและข้อกำหนดที่ระบุว่าไม่ระบุก็ได้](./docs/images/line-messaging-policy.jpg)

![กล่องยืนยันชื่อบัญชีและโพรไวเดอร์](./docs/images/line-messaging-provider-confirm.jpg)

![Messaging API ขึ้นสถานะกำลังใช้งาน](./docs/images/line-manager-messaging-active.jpg)

</details>

## 3. สร้าง Worker และวางโค้ด

1. เข้า [Cloudflare Dashboard](https://dash.cloudflare.com/) ใช้ **Workers Free** แล้วเปิด **Compute → Workers & Pages → Create application → Start with Hello World!** ตั้ง **Worker name** แล้วกด **Deploy**

   ![หน้า Deploy Hello World แสดงช่อง Worker name และปุ่ม Deploy](./docs/images/cloudflare-create-worker.jpg)

2. เปิด Worker ที่สร้างแล้วกด **Edit code** ดาวน์โหลด `line-news-bot.mjs` จากปุ่มด้านบน เปิดด้วยโปรแกรมอ่านข้อความ แล้วคัดลอกโค้ดทั้งหมดมาวางแทนโค้ดใน `worker.js` กด **Deploy** อีกครั้ง หากขึ้นว่าแก้ได้เฉพาะเวอร์ชันล่าสุด ให้เลือกเวอร์ชัน **Latest** ในตัวแก้โค้ด
3. กด **Visit** หรือคัดลอก URL `https://…workers.dev` จากหน้า **Overview** เก็บไว้ใช้ในขั้น Webhook

   ![ตำแหน่งปุ่ม Visit และ Deploy ในตัวแก้โค้ด Cloudflare](./docs/images/cloudflare-editor-deploy.jpg)

## 4. เก็บคีย์ LINE ใน Cloudflare

1. เข้า [LINE Developers Console](https://developers.line.biz/console/) เลือกโพรไวเดอร์และช่องของ OA ที่เพิ่งตั้งค่า
2. เปิด **Basic settings → Channel secret** แล้วคัดลอกค่าไว้สำหรับ `LINE_SECRET`
3. เปิด **Messaging API → Channel access token (long-lived)** ถ้ายังไม่มีโทเคน ให้กด **Issue** แล้วคัดลอกไว้สำหรับ `LINE_TOKEN`

<details>
<summary>ภาพข้อ 1–3 · จุดคัดลอก Channel secret และ Channel access token</summary>

![หน้าและแท็บของช่อง Messaging API ใน LINE Developers](./docs/images/line-dev-channel-tabs.jpg)

![ตำแหน่ง Channel secret โดยปิดค่าจริงไว้](./docs/images/line-dev-channel-secret.jpg)

![ตำแหน่งปุ่ม Issue สำหรับ Channel access token แบบ long-lived](./docs/images/line-dev-token-issue.jpg)

</details>

4. กลับไปที่ Cloudflare เลือก **Worker → Settings → Runtime variables and secrets → Add variable** ในเมนูด้านขวาชื่อ **Variables and secrets**

   ![เมนูด้านขวาของ Worker Settings แสดง Variables and secrets](./docs/images/cf-settings-nav.jpg)

5. เลือก **Production** ใส่ชื่อในช่อง **Key** กับค่าจาก LINE ในช่อง **Value** แล้วติ๊ก **Secret** ทำให้ครบทั้งสองค่า

   | Key | Value |
   | --- | --- |
   | `LINE_SECRET` | ค่าจาก **Channel secret** |
   | `LINE_TOKEN` | ค่าจาก **Channel access token (long-lived)** |

   ![ฟอร์ม Add environment variable แสดง Production ช่อง Key และตัวเลือก Secret](./docs/images/cloudflare-add-secret.jpg)

6. กด **Add 1 variable and deploy** หรือ **Add 2 variables and deploy** ตามจำนวนที่กรอก หลัง Deploy ทั้งสองแถวควรขึ้น **Secret** และ **Value encrypted** เก็บค่าจริงไว้ใน Cloudflare [เอกสาร Cloudflare Secrets](https://developers.cloudflare.com/workers/configuration/secrets/#via-the-dashboard)

   ![Cloudflare แสดง Secret ทั้งสองแถวโดยปิดค่าจริง](./docs/images/cf-demo-encrypted-secrets.jpg)

## 5. ใส่ Webhook ใน LINE

1. ใน LINE Developers Console เปิด **Messaging API → Webhook URL → Edit** วาง URL ของ Worker แล้วเติม `/webhook` ต่อท้าย เช่น `https://my-news.example.workers.dev/webhook` กด **Update**

   ![ช่อง Webhook URL และปุ่ม Update โดยเว้น URL จริงไว้](./docs/images/line-webhook-edit-empty.jpg)

2. กด **Verify** เมื่อขึ้น **Success** ให้กด **OK** แล้วเปิด **Use webhook** [คู่มือ Webhook ของ LINE](https://developers.line.biz/en/docs/messaging-api/building-bot/#setting-webhook-url)

   ![LINE Developers แสดงผล Verify ว่า Success](./docs/images/line-webhook-verify-success.jpg)

   ![สวิตช์ Use webhook ที่เปิดแล้ว](./docs/images/line-webhook-enabled.jpg)

## 6. เลือกแชตและทดสอบ

1. สแกน QR ในแท็บ **Messaging API** เพื่อเพิ่มบอทเป็นเพื่อน เลือกแชตที่จะรับข่าวหนึ่งห้องต่อ Worker
   - **แชตส่วนตัว** เปิดแชตกับบอท
   - **กลุ่ม** เปิด **Allow bot to join group chats** ใน LINE Developers แล้วเชิญบอทเข้ากลุ่ม LINE อนุญาตให้มี OA หนึ่งบัญชีต่อกลุ่ม [คู่มือ LINE สำหรับกลุ่ม](https://developers.line.biz/en/docs/messaging-api/group-chats/)
2. พิมพ์ **รหัสห้อง** ในแชตที่เลือก แล้วคัดลอกเฉพาะรหัสที่บอทตอบกลับ
3. ใน Cloudflare กลับไปที่ **Runtime variables and secrets → Add variable** เลือก **Production** ใส่ `TARGET_ID` ในช่อง **Key** วางรหัสใน **Value** ติ๊ก **Secret** แล้วกด **Add 1 variable and deploy**

   ![ตาราง Cloudflare แสดง TARGET_ID เป็น Secret และ Value encrypted](./docs/images/cf-demo-target-encrypted.jpg)

4. พิมพ์ **ข่าววันนี้** ในแชตเดิม ปัดดูหมวด SEO / Search / AI แล้วแตะพาดหัวเพื่อเปิดบทความต้นทาง ภาพนี้มาจากการทดสอบจริง รอบนั้นหมวด Search ไม่มีข่าวใหม่ใน 24 ชั่วโมง

   ![การ์ดข่าวจริงจาก BIQDADDY News Demo แยกหมวด SEO Search และ AI](./docs/images/line-live-carousel.png)

ถ้ามีข้อความตอบกลับทั่วไปมาคู่กับการ์ด เปิด LINE Official Account Manager → **ตั้งค่า → ตั้งค่าการตอบกลับ** แล้วปิด **ข้อความตอบกลับอัตโนมัติ** โดยเปิด **Webhook** ไว้

<details>
<summary>ภาพเมนูสำหรับปิดข้อความตอบกลับอัตโนมัติ</summary>

![ไซด์บาร์ตั้งค่าการตอบกลับ แสดง Webhook เปิดและข้อความตอบกลับอัตโนมัติปิด](./docs/images/line-manager-auto-reply-off.jpg)

</details>

## 7. ตั้งเวลาส่งทุกเช้า

1. ใน Cloudflare เปิด **Worker → Settings → Trigger events** ที่ **Cron triggers** กด **Add**
2. เลือกแท็บ **Cron expression** ใส่ `30 1 * * *` แล้วกด **Add** เวลาที่แสดงคือ **01:30 UTC** ตรงกับ **08:30 น. เวลาไทย** การตั้งค่าอาจใช้เวลาถึง 15 นาทีจึงมีผล [เอกสาร Cloudflare Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/)

   ![ช่อง Cron expression แสดง 30 1 * * * และเวลาส่ง 01:30 UTC](./docs/images/cloudflare-cron-expression.jpg)

3. เช็กว่ามีตารางเวลาใน **Cron triggers** แล้วตรวจแชตเมื่อถึงรอบส่งจริง

## เพิ่มเว็บข่าวของคุณ

เปิด **Cloudflare → Worker ของคุณ → Edit code** แล้วหา `const feeds = [` ที่ต้นไฟล์ ใน [ไฟล์บอทบน GitHub](./line-news-bot.mjs#L2-L6) อยู่ **บรรทัด 2–6** หนึ่งบรรทัดในรายการแทนหนึ่งฟีดข่าว

### เลือก URL ของฟีด

1. เปิดเว็บที่อยากติดตาม มองหาลิงก์ **RSS**, **Atom** หรือ **Feed** ในหน้า Blog หรือท้ายเว็บ เลือกฟีดของหมวดที่อยากอ่าน ถ้าเว็บมีหลายฟีด
2. คัดลอกลิงก์ฟีดแบบเต็ม เริ่มด้วย `https://` แล้วลองเปิดในเบราว์เซอร์ ฟีดควรเปิดได้โดยไม่ต้องล็อกอิน มีรายการหลายบทความพร้อมพาดหัว ลิงก์ และวันที่ ในมุมมองโค้ดมักเห็น `<rss>` กับ `<item>` หรือ `<feed>` กับ `<entry>`
3. ถ้าหาลิงก์ไม่เจอและเว็บใช้ WordPress ลองต่อท้าย `/feed/` หลัง URL หน้าบล็อก เช่น `https://wordpress.org/news/feed/` แล้วลองเปิดดูอีกครั้ง เว็บที่ไม่มีฟีดสาธารณะจะใช้กับไฟล์บอทรุ่นนี้ไม่ได้ [คู่มือฟีดของ WordPress](https://developer.wordpress.org/advanced-administration/wordpress/feeds/)

### เพิ่ม แก้ หรือลบเว็บ

| ต้องการทำอะไร | แก้ตรงไหน |
| --- | --- |
| เพิ่มเว็บ | เพิ่มบรรทัดใหม่ใน `feeds` ก่อน `];` ให้แต่ละบรรทัดลงท้ายด้วยลูกน้ำ `,` |
| แก้เว็บเดิม | เปลี่ยนค่าระหว่างเครื่องหมายคำพูดของ `name` (ชื่อที่แสดง), `url` (ลิงก์ฟีด) หรือ `category` (ชื่อหมวดที่กำหนดใน `colors`) |
| ลบเว็บ | ลบทั้งบรรทัดของเว็บนั้น ตั้งแต่ `{` ถึง `},` และเก็บ `const feeds = [` กับ `];` ไว้ |

#### ตั้งหมวดของคุณเอง

แก้ `const colors` ที่ [บรรทัด 8](./line-news-bot.mjs#L8) เพื่อกำหนดชื่อและสีหัวการ์ด แล้วใช้ชื่อเดียวกันใน `category` ของฟีด ตัวอย่างชุดเว็บสำหรับติดตามกีฬาและวิทยาศาสตร์ สามารถใช้แทนส่วน `feeds` และ `colors` ที่ต้นไฟล์ได้ [ฟีดกีฬา BBC](https://support.bbc.co.uk/platform/feeds/SportFeeds.htm) · [ฟีดข่าว NASA](https://www.nasa.gov/rss-feeds/)

```js
const feeds = [
  { category: "กีฬา", name: "BBC Sport", url: "https://feeds.bbci.co.uk/sport/rss.xml" },
  { category: "วิทยาศาสตร์", name: "NASA", url: "https://www.nasa.gov/news-release/feed/" },
];

const colors = { "กีฬา": "#166534", "วิทยาศาสตร์": "#1D4ED8" };
```

ชื่อหมวดต้องตรงกันทั้ง `feeds` และ `colors` บอทจะใช้ชื่อหมวดที่ตั้งไว้กับการ์ดและข้อความแจ้งเตือนโดยอัตโนมัติ

เสร็จแล้วกด **Deploy** และพิมพ์ **ข่าววันนี้** ใน LINE บอทเลือกพาดหัวที่เผยแพร่หรืออัปเดตใน 24 ชั่วโมงล่าสุด การ์ดหนึ่งใบแสดงได้สูงสุด 8 ข่าว หากหมวดนั้นมีข่าวมากกว่านี้จะขึ้นใบต่อ ถ้าเว็บที่เพิ่มยังไม่ขึ้น ให้ตรวจวันที่เผยแพร่หรืออัปเดตในฟีด

## ถ้าติดตรงไหน

- **Verify ไม่ผ่าน** เช็กว่า URL ขึ้นต้นด้วย `https://` และลงท้ายด้วย `/webhook` จากนั้นตรวจ `LINE_SECRET` ว่ามาจากช่อง LINE เดียวกันและ Deploy แล้ว
- **พิมพ์รหัสห้องแล้วเงียบ** เช็กว่าเปิด **Use webhook** และตั้ง `LINE_TOKEN` แล้ว คำสั่งนี้ใช้ได้ก่อนตั้ง `TARGET_ID` เท่านั้น เมื่อต้องการเปลี่ยนห้อง ให้ลบ `TARGET_ID` จาก Worker กด Deploy แล้วขอรหัสในห้องใหม่
- **พิมพ์ข่าววันนี้ได้ แต่ข่าวตามเวลาไม่มา** เช็ก Cron และโควตาส่งข้อความของ LINE OA รวมถึงดู **View events** ในส่วน **Trigger events** ของ Worker

[ตั้งชื่อและรูปกลุ่ม LINE](./docs/line-appearance.md) · [โพสต์ Facebook พร้อมคัดลอก](./docs/facebook-copy.md) · [ตัวอย่างระบบส่งลิงก์จากคอมเมนต์](./docs/facebook-messenger.md)

หากแจกไฟล์ต่อ ให้เก็บข้อความสิทธิ์ของไลบรารีอ่าน XML ที่อยู่ในไฟล์ไว้ด้วย

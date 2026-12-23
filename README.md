# Christmas Wish 🎄

การ์ดคริสต์มาสแบบหน้าเดียวสำหรับส่งคำอวยพรให้เพื่อน พร้อมแอนิเมชันและมุกแจ้งเตือนหลอกเล่น ทุกอย่างอยู่ในไฟล์ HTML เดียว

## เริ่มใช้งาน

เปิดไฟล์ `index.html` ด้วยเบราว์เซอร์ หรือส่งไฟล์นี้ให้เพื่อนเปิดได้โดยตรง ไม่ต้องติดตั้งโปรแกรมหรือเปิดเซิร์ฟเวอร์

ฟอนต์จาก Google Fonts ต้องใช้อินเทอร์เน็ต หากโหลดไม่ได้ การ์ดจะใช้ฟอนต์สำรองที่กำหนดไว้แทน

## ภายในการ์ด

- สลับภาษาไทยและอังกฤษได้จากปุ่มมุมขวาล่าง (มุมขวาบนบนมือถือ) โดยเริ่มต้นเป็นภาษาไทย
- มีหิมะ แสงออโรรา ซานต้ากับกวาง และดาวตกเป็นระยะ คลิกหรือแตะหน้าจอเพื่อเรียกดาวตกเพิ่มได้
- กดปุ่มหรือกล่องของขวัญใต้ต้นไม้เพื่อเปิดการ์ดคำอวยพร
- หลังเปิดคำอวยพรสักครู่ จะพบกับหน้าต่างแจ้งเตือนมุกสุ่ม 6 สไตล์ กดปุ่มเพื่อดูเฉลยและรับพลุกระดาษ แล้วเลือก **มีอะไรอีก** เพื่อสุ่มมุกถัดไป หรือกดหยุดเพื่ออ่านข้อความปิดท้าย
- กดเล่นมุกต่อครบ 10 ครั้งจะเจอ easter egg
- จำนวนเงิน Bitcoin และหุ้นในมุกเป็นตัวเลขสุ่ม ไม่มีการเข้าถึงบัญชีจริง
- มีเพลงบรรเลงและเสียงกระดิ่งเมื่อซานต้าบินผ่าน เสียงเริ่มเมื่อคลิกหรือแตะหน้าจอครั้งแรก และเปิด/ปิดได้จากปุ่มลำโพงข้างปุ่มภาษา
- รองรับการตั้งค่าลดการเคลื่อนไหวของอุปกรณ์

## ปรับแต่ง

แก้ไฟล์ `index.html` ด้วยโปรแกรมแก้ไขข้อความ:

- คำอวยพรและข้อความส่วนต่าง ๆ ของการ์ดอยู่ในตัวแปร `translations` โดยแยกเป็น `th` และ `en`
- มุกทั้งหมดอยู่ในตัวแปร `PRANKS` แยกตามสไตล์ ใส่ข้อความและคำเฉลยทั้ง `th` และ `en` เพิ่มหรือลบได้โดยไม่ต้องแก้ส่วนอื่น
- หัวข้อของแต่ละสไตล์อยู่ใน `PRANK_STYLES` ข้อความปุ่มอยู่ใน `PRANK_BUTTONS` และข้อความปิดท้ายอยู่ใน `FINAL_MESSAGE`
- ชื่อหุ้นที่สุ่มในมุกอยู่ใน `STOCKS`
- ความดังเพลงอยู่ใน `BGM_VOLUME` ส่วนความดังกระดิ่งอยู่ที่ `bells` ใน `sleighLanes()` ไฟล์เสียงฝังแบบ AAC (base64) ไว้ท้าย `index.html`
- เวลาก่อนมุกเด้งอยู่ใน `PRANK_DELAY` หน่วยเป็นมิลลิวินาที
- สี รูปทรง และแอนิเมชันอยู่ในส่วน `<style>` ภายในไฟล์เดียวกัน

พลุกระดาษใช้ [canvas-confetti](https://github.com/catdad/canvas-confetti) 1.9.4 (ISC License) ซึ่งฝังอยู่ใน `index.html` แล้ว

## การ์ดของแต่ละปี

`index.html` คือการ์ดปีปัจจุบัน ส่วนฉบับของแต่ละปีเก็บไว้ที่ `<ปี>/index.html` เช่น `2026/index.html`

1. แก้ `index.html` จนพร้อมส่ง
2. คัดลอกไปไว้ที่ `<ปี>/index.html`
3. ปีถัดไปให้แก้ `index.html` ต่อ โดยไม่แก้ฉบับของปีก่อน ยกเว้นบั๊กที่กระทบผู้รับ

## เผยแพร่บน GitHub Pages

เมื่อพร้อมเผยแพร่ ให้นำไฟล์ขึ้น repository แล้วเปิด GitHub Pages จากการตั้งค่าของ repository โดยเลือก branch และโฟลเดอร์ที่เก็บไฟล์ การ์ดจะเปิดจาก URL หลักของเว็บไซต์ได้ทันที เพราะไฟล์ชื่อ `index.html`

โปรเจกต์นี้ยังไม่ได้ตั้งค่าหรือเผยแพร่ GitHub Pages

Music by <a href="https://pixabay.com/users/clavier-music-16027823/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=280737">Clavier Clavier</a> from <a href="https://pixabay.com/music//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=280737">Pixabay</a>

Sound Effect by <a href="https://pixabay.com/users/dragon-studio-38165424/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=451852">DRAGON-STUDIO</a> from <a href="https://pixabay.com/sound-effects//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=451852">Pixabay</a>

---

© _2026 Namchok Singhachai_. Christmas Wish is released under the MIT License.

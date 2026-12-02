---
permalink: /
---
# Cryptography
> (วิทยาการเข้ารหัสลับ) คือศาสตร์และเทคนิคการแปลงข้อมูลให้คนที่ไม่ได้รับอนุญาตอ่านหรือแก้ไขไม่ได้ ใช้เพื่อปกป้องข้อมูลให้ปลอดภัยทั้งตอนเก็บและตอนส่ง  
>  
> #### หลักการพื้นฐาน
> * การเข้ารหัส (Encryption): แปลงข้อความปกติ (Plaintext) เป็นข้อความที่อ่านไม่ออก (Ciphertext) โดยใช้อัลกอริทึมและกุญแจ (Key)  
> * การถอดรหัส (Decryption): แปลง Ciphertext กลับเป็น Plaintext ด้วยกุญแจที่ถูกต้อง

# นิยามจาก CISPP
* Secret writing. Today provides the ability to achieve confidentiality, integrity, authenticity, non-repudiation, and access control.

# นิยามจากแหล่งอื่น
จาก [NIST(National Institute of Standards and Technology)](https://www.nist.gov/)
* The discipline that embodies the principles, means, and methods for providing information security, including confidentiality, data integrity, source authentication, and non-repudiation.

# คำแปลด้วย GenAI
## 1. Claude (opus 5.5 Medium)

#### นิยามจาก CISPP
* การเขียนลับ ในปัจจุบันใช้เพื่อรักษาความลับ (Confidentiality) ความถูกต้องสมบูรณ์ (Integrity) ความถูกต้องแท้จริงของตัวตนหรือแหล่งที่มา (Authenticity) การห้ามปฏิเสธความรับผิดชอบ (Non-repudiation) และการควบคุมการเข้าถึง (Access Control)

#### นิยามจากแหล่งอื่น
* ศาสตร์ที่รวมหลักการ วิธีการ และกระบวนการสำหรับรักษาความมั่นคงปลอดภัยของสารสนเทศ ได้แก่ การรักษาความลับ (Confidentiality) ความถูกต้องสมบูรณ์ของข้อมูล (Data Integrity) การยืนยันแหล่งที่มา (Source Authentication) และการห้ามปฏิเสธความรับผิดชอบ (Non-repudiation)

## 2. Gemini (4 Neon)
#### นิยามจาก CISPP
* การเขียนข้อความลับ (หมายถึง Cryptography หรือการเข้ารหัสลับ) ในปัจจุบันช่วยให้สามารถบรรลุเป้าหมายด้าน การรักษาความลับ (Confidentiality), ความถูกต้องสมบูรณ์ของข้อมูล (Integrity), ความแท้จริง (Authenticity), การห้ามปฏิเสธความรับผิดชอบ (Non-repudiation) และ การควบคุมการเข้าถึง (Access control)

#### นิยามจากแหล่งอื่น
* ศาสตร์ที่รวบรวมหลักการ แนวทาง และวิธีการเพื่อสร้างความมั่นคงปลอดภัยของสารสนเทศ รวมถึง การรักษาความลับ (Confidentiality), ความถูกต้องสมบูรณ์ของข้อมูล (Data integrity), การพิสูจน์ตัวตนของแหล่งที่มา (Source authentication) และ การห้ามปฏิเสธความรับผิดชอบ (Non-repudiation)

## Cryptography กับตัวอย่างในชีวิตจริงที่พบเจอและจำเป็นในชีวิตประจำวัน

#### 1. การใช้แอปพลิเคชันธนาคารออนไลน์
* เมื่อเราใช้แอปธนาคารโอนเงินหรือทำธุรกรรมออนไลน์ ระบบจะเข้ารหัสข้อมูลผ่านช่องทางที่ปลอดภัย เพื่อปกป้องข้อมูลที่ส่งระหว่างอุปกรณ์ของเรากับระบบธนาคาร
ตัวอย่างเช่น ข้อมูลการเข้าสู่ระบบและข้อมูลธุรกรรม

#### 2. การส่งข้อความส่วนตัว
* แอปส่งข้อความบางแอปมีระบบ End-to-End Encryption (การเข้ารหัสตั้งแต่ต้นทางถึงปลายทาง) เพื่อป้องกันไม่ให้บุคคลอื่นอ่านข้อความระหว่างการส่ง
ระบบแบบนี้ทำให้มีเพียงผู้ส่งกับผู้รับที่ได้รับอนุญาตเท่านั้นที่อ่านเนื้อหาข้อความได้

#### 3. การเข้าใช้งานเว็บไซต์ผ่าน HTTPS
* เว็บไซต์ที่ขึ้นต้นด้วย HTTPS และมีรูปแม่กุญแจบนแถบที่อยู่ใช้โปรโตคอล TLS เข้ารหัสข้อมูลระหว่างเบราว์เซอร์กับเว็บไซต์ เพื่อป้องกันการดักจับข้อมูลระหว่างทาง
ตัวอย่างเช่น การกรอกรหัสผ่าน ข้อมูลส่วนตัว หรือข้อมูลบัตรเครดิตบนเว็บไซต์ช้อปปิ้งออนไลน์

# แหล่งอ้างอิง
* [ISC2 CISSP Student Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary)
* [NIST Glossary — cryptography](https://csrc.nist.gov/glossary/term/cryptography)

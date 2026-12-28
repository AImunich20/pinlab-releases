<p align="center"><img src="icon.svg" width="112" alt="Pin Lab"></p>
<h1 align="center">Pin Lab</h1>
<p align="center"><b>สั่งและอ่านขา Arduino จากใน Arduino IDE โดยไม่ต้องเขียนโค้ด</b></p>
<p align="center">
  <a href="https://github.com/AImunich20/pinlab-releases/releases/latest/download/PinLab.zip"><img src="https://img.shields.io/badge/%E2%AC%87%20%E0%B8%94%E0%B8%B2%E0%B8%A7%E0%B8%99%E0%B9%8C%E0%B9%82%E0%B8%AB%E0%B8%A5%E0%B8%94-PinLab.zip-2b6777?style=for-the-badge" alt="ดาวน์โหลด PinLab.zip"></a>
</p>
<p align="center">
  ฟรี · Mac และ Windows · ต้องมี <a href="https://www.arduino.cc/en/software">Arduino IDE 2</a> · อัปเดตในตัว<br>
  <a href="https://aimunich20.github.io/pinlab-releases/">หน้าเว็บ</a> ·
  <a href="https://github.com/AImunich20/pinlab-releases/releases">ทุกเวอร์ชัน</a> ·
  <a href="#english">English</a>
</p>

![Pin Lab ใน Arduino IDE](images/stream.png)

> **สถานะตอนนี้:** ทดสอบกับชิปจำลองและบอร์ดจำลองบน Mac แล้ว ยังไม่ได้ทดสอบกับบอร์ดจริงหรือบน Windows ครั้งแรกให้ลองกับไฟ LED ก่อนต่อมอเตอร์หรือรีเลย์

## ติดตั้ง

1. ดาวน์โหลด [**PinLab.zip**](https://github.com/AImunich20/pinlab-releases/releases/latest/download/PinLab.zip) แล้วแตกไฟล์ทั้งหมด
2. **Mac:** เปิด `install-mac.command` · **Windows:** เปิด `install-windows.bat`
3. ปิดและเปิด Arduino IDE ใหม่ แล้วกด **Pin Lab** ที่แถบล่าง

ถ้า macOS ไม่ยอมเปิดไฟล์ ให้กด **Done** แล้วไปที่ **System Settings → Privacy & Security → Open Anyway** ส่วน Windows ถ้าขึ้น SmartScreen ให้กด **More info → Run anyway** ระบบเตือนเพราะไฟล์ยังไม่ได้ลงทะเบียนกับ Apple หรือ Microsoft

ยังไม่มีบอร์ดก็ลองได้ เลือก **Arduino Uno (จำลอง)** แล้วกดเชื่อมต่อ

## ใช้กับบอร์ดจริง

1. เสียบบอร์ด กด **ค้นหา** แล้วเลือกพอร์ต
2. กด **ติดตั้งเฟิร์มแวร์** ครั้งเดียวต่อบอร์ด (**โปรแกรมเดิมบนบอร์ดจะถูกเขียนทับ**)
3. แตะขาบนรูปเพื่อเริ่มใช้งาน

## ทำอะไรได้

- ตั้งโหมดขา เปิด/ปิด และปรับ PWM
- อ่านค่าครั้งเดียวหรือต่อเนื่อง ดูกราฟสด และบันทึก CSV
- ตั้งกฎที่ทำงานบนบอร์ดเอง เช่น ถ้า A0 เกิน 500 ให้เปิด D6
- สั่งจาก Terminal ด้วย `read`, `write`, `stream`
- ปิดขาออกเองใน 2 วินาที เมื่อโปรแกรมปิด ค้าง หรือสายหลุด

"ปิด" หมายถึง LOW ถ้าใช้รีเลย์แบบ active-low ให้ตั้ง "เมื่อหลุดการเชื่อมต่อ" ของขานั้นเป็น HIGH

ใช้ได้กับบอร์ดที่ลงโปรแกรมผ่าน Arduino IDE และมี Serial ผ่าน USB เฟิร์มแวร์คอมไพล์ผ่านแล้ว 22 รุ่น เช่น Uno, Nano, Mega, R4, ESP32, ESP8266, Pico และ STM32 ใช้ไม่ได้กับชิปเล็กอย่าง ATtiny85

![กฎบนบอร์ด](images/rule.png)

## อัปเดต

Pin Lab ตรวจหารุ่นใหม่เมื่อเปิด IDE แล้วถามก่อนติดตั้ง ถ้าอยากตรวจเอง กดไอคอนชิปที่แถบซ้าย แล้วเลือก **ตรวจหาอัปเดต** ทุกอัปเดตต้องมีลายเซ็นที่ถูกต้องจึงจะติดตั้งได้ การตรวจหาเพียงดาวน์โหลดไฟล์จากหน้านี้ ไม่ส่งข้อมูลของคุณ

## ถอนการติดตั้ง

เปิด `uninstall-mac.command` หรือ `uninstall-windows.bat` แล้วเปิด IDE ใหม่

<a id="english"></a>
## English

**Pin Lab** adds a pin control panel to the real Arduino IDE 2. Click a pin to set its mode, switch it or change PWM, plot readings live, save CSV and run simple rules on the board, without writing a sketch. The interface is in Thai.

1. [Download **PinLab.zip**](https://github.com/AImunich20/pinlab-releases/releases/latest/download/PinLab.zip) and extract it.
2. Open `install-mac.command` or `install-windows.bat`, then restart Arduino IDE and click **Pin Lab** in the status bar.
3. For a real board, install the firmware once from the panel. **This replaces the sketch on the board.**

Status: tested on Mac with an emulated chip and simulated boards. Not yet tested on physical boards or on Windows. Try an LED first.

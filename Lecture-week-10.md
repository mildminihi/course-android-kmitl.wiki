Unit test : โค้ดแต่ละบรรทัดทำงานถูกต้องหรือไม่ run ได้ทุกบรรทัดหรือไม่

Agile Testing มี4 Quadrant
* 1.Automated : Unit Test เทสที่ระดับSource Code ไม่ต้องรันแอพ อัตโนมัติทั้งหมด 100% 
* 2.Automated & Manual
* 3.Manual : ความสวยงาม
* 4.Tools : Security

Android Testing ขาดคนเขียนที่ดี

UI-Less testing ต้องการอีมู แต่ไม่เปิด UI

จำนวน Unit Test มากกว่า UI Test 
UI Test ความคิดของคนใช้งานจริงๆไม่เยอะเป็น Success
Unit Test ต้องเทสทั้ง success และ fail

Tools ของแต่ละเทส
UI Test : Espresso/UI Automator
UI-Less testing : Instrumentation test
Unit Test : JUnit + Mockito

ถ้าใส่ folder test ไม่ต้องการ EMU

code ที่เราเขียนมี test มาครอบคลุมกี่ %
โดยใช้ jacoco

บรรทัดที่ 26 บอกว่าให้เปิดการบันทึกผลของ coverage : Testcoverageenable true

บรรทัดที่ 27 ระบุเวอร์ชั่นของ Jacoco

ตั้งแต่บรรทัดที่ 42 ลงมา fullcoveragereport รวมทั้ง unittest และ uitest มารวมกันให้

gradlew tasks ลิสว่ามี task ไรบ้าง
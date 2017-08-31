# Lecture week 3
การกดปุ่มมี 3 แบบ
การทำงานของ android เป็น single thread(main thread)
นักพัฒนาทำไงก็ได้ให้ไม่แคช
แต่ละการทำงานถูกเข้าคิวไว้แล้วทำงานทีละ Event
อย่าให้มี layout เกิน 3-5ชั้น ไม่งั้นการแสดงผลจะช้า
## # MVC
### Model
ดึงข้อมูลแล้วเก็บไว้
### View
เอาข้อมูลจาก model มาแสดงผลแต่ไม่มีหน้าที่ว่าจะต้องแสดงเมื่อไหร่
ทุกอย่าง extend มาจาก view class
อย่ามีชั้นเยอะเพราะ view เป็น tree root
### Controller
ดักจับ Event หรือ action และสั่งให้ view ทำการแสดงผล
invalidate ขอเก่าลบทิ้งเรนเดอร์ใหม่

tool\bin\uiautomatorviewer
android refersh 60 ครั้งต่อวิ
บางงานเกินการบลอคทำให้อันอื่นไม่สามารถเข้าได้
ระวังเรื่อง data แสดงผืดหน้า
มี 2 thread 1.Main Thread background Thread
แต่ Oreo จะ kill BG Thread ที่รันนานทิ้ง
Widget ส่วนที่ผู้ใช้เห็น
เก็บไฟล์string resource
อย่าเขียน+""

tool>>layout inspector

## Project
* ให้ลอคอินเฟสบุคทวิตเตอร์
* ดึงข้อมูลได้
* ไม่ซ้ำกันส่งอาทิตย์หน้า

ส่งงานใช้ folder ชื่อเดียวกัน

ความรู้ที่ได้เพิ่มจากการบ้าน >>> การใช้ onTouchEvent เพื่อรับค่าจากการกดหน้าจอ
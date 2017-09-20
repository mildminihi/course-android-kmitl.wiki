#  Fragment 
เรียกได้ว่าเป็น Component ที่หยิบความสามารถของ Activity มาใช้ ช่วยแยกการทำงานออกเป็นส่วนๆ โดยที่ไม่ให้ Activity รับภาระการทำงานจนมากเกินไป ซึ่งจุดเด่นของ Fragment ก็คือสามารถนำไปใช้งานซ้ำได้ (Reusable) โดย Activity หนึ่งตัวสามารถมี Fragment หลายๆตัวก็ได้ แต่ Fragment แต่ละตัวนั้นก็จะเหมือนกันหรือไม่เหมือนกันก็ได้ จึงทำให้มียืดหยุ่นในการนำไปใช้งานค่อนข้างสูง
Fragment เรียกได้ว่าเกิดมาเพื่อ Activity เลยก็ว่าได้ แต่ไม่ได้สืบทอดมาจาก Activity โดย Fragment แต่ละตัวสามารถผูกเข้ากับ Layout เพื่อแสดงผลได้ (ทำหน้าที่เป็น Controller คล้ายกับ Activity) มี Life Cycle เป็นของตัวเอง (ต่างกับ Activity เล็กน้อย) เพื่อให้จัดการกับการทำงานใน Fragment นั้นๆได้สะดวก

โดยที่ Fragment นั้นจะมีสองแบบคือ API แบบที่มากับ Android 3.0 Honeycomb และแบบที่เป็น Android Support Library v4 เพื่อให้สามารถทำงานบนแอนดรอยด์เวอร์ชันเก่าๆได้
* android.app.Fragment
* android.support.v4.app.Fragment

### Lifecycle ของ Fragment จะมีดังนี้
* onAttach
* onCreate
* onCreateView
* onActivityCreated
* onStartonResume
* onPauseonStop
* onDestroyView
* onDestroy 
* onDetach

## BackStack 
จะช่วยให้สามารถดึง Fragment ตัวเก่าที่เคยแปะไว้ กลับขึ้นมาทำงานต่อจากเดิมได้ทันทีโดยไม่ต้องไปสร้างใหม่ให้วุ่นวาย ซึ่งเบื้องหลังการทำงานของ BackStack ก็คือจะ Recreate Fragment ตัวนั้นๆในภายหลัง เมื่อต้องการดึง Fragment ขึ้นมาจาก BackStack เพื่อให้ทำงานต่อ

ดังนั้นเมื่อ Fragment ใดๆก็ตามถูกส่งเข้าไปใน BackStack (มี Fragment ตัวใหม่สร้างขึ้นมาแทนที่) ก็จะทำให้ Fragment ตัวนั้นหยุดทำงานและถูกทำลายทิ้ง แต่ยังคงเก็บข้อมูลต่างๆผ่าน Save/Restore Instance State ได้ ซึ่งจะช่วยให้ Fragment สามารถกลับมาทำงานได้ต่อ หลังจากที่ถูก Recreate ขึ้นมาใหม่

        
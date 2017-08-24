# Linear Layout 
คือ View Group ตัวหนึ่ง เปรียบเสมือนตัว Container (เอาไว้รวม View หรือ Widget ต่างๆเข้าด้วยกัน) โดย Linear Layout เป็น Layout ที่เอาไว้จัดเรียง View ภายใน ซึ่งสามารถเรียงกันไปเรื่อยๆ เป็นเส้นตรง จากบนลงล่าง (Vertical) หรือ จากซ้ายไปขวา (Horizontal) เท่านั้น
## weight_sum 
คือ ค่าผลรวมของอัตราส่วน ใน Layout ของเรา ตัว weight_sum จะถูกกำหนดที่ LinearLayout เพื่อระบุว่า View ภายใน LinearLayout นั้นจะมีผลรวมของ layout_weight เท่าไหร่ หากไม่ได้กำหนด default ของมันคือ 1 ทีนี้เราลองกำหนด weight_sum ให้กับ LinearLayout ดู โดยใส่เป็น 2 ส่วน TextView ทั้งหมด ไม่ได้เปลี่ยนแปลง
## layout_gravity 
คือ การปรับค่าตำแหน่ง (gravity) ของ View หรือ Layout เทียบกับขนาดของ Parent เช่น Parent มีขนาดกว้าง และสูง เต็มหน้าจอ หากเราเซต layout_gravity แบบ center ก็จะทำให้ View หรือ Layout นั้นๆ จะอยู่กึ่งกลางของหน้าจอพอดี ดังเช่น ปรับให้ TextView อยู่ทางขวาของ Layout
## gravity 
คือ การปรับตำแหน่ง (gravity) ของ content ภายใน View นั้นๆ เช่น TextView มีความกว้างเต็มจอ และความสูงเท่ากับ wrap_content หากเรามีข้อความที่สั้นๆ ซัก 5 ตัวอักษร เมื่อเราปรับ gravity เป็น center ตัวข้อความใน TextView มันก็จะไปอยู่กึ่งกลางของ View นั้นๆ หรืออย่างเช่น ปรับให้ TextView ซึ่งมีขนาด 200x200dp ให้อยู่กึ่งกลางของ LinearLayout
# RelativeLayout 
คือ View Group ตัวหนึ่งที่เอาไว้สำหรับแสดง Child View โดยที่การจัดเรียงกันจะมีความสัมพันธ์หรือเกี่ยวข้องกัน Relative มี 2 แบบ คือ Relative แบบอ้างอิงกับ Parent และ Relative ที่อ้างอิงกับ View ด้วยกันเอง 
# คีย์ลัด
* cmd+opt+l = reformat code ช่วยจัดโค้ดเราให้เป็นระเบียบ ตรงนี้เราสามารถสั่งให้ optimize import ไปในตัวได้ด้วย
* cmd+d = duplicate line/block ก้อปปี้ทั้งบรรทัด หรือทั้ง selection
* cmd+backspace = delete line ลบทั้งบรรทัด
* cmd+shift+/ = comment/uncomment ทั้ง block
* cmd+shift+a = find action เรียกกล่องขึ้นมาเพื่อพิมพ์หาทุกอย่างที่ android studio ทำได้
* ctrl+space = basic completion แสดงทุกอย่างใน scope มาให้เลือกว่าเราจะพิมพ์อะไรกด enter เพื่อเติม หรือกด tab เพื่อ replace
* ctrl+shift+space = smart completion อันนี้มาแบบตรง type
* cmd+n = generate ช่วยเจนโค้ดตามสถาณการณ์
* shift, shift (กด shift 2 ที) = search everywhere เสกกล่องมาพิมพ์หาทุกอย่างในโปรเจค หาคลาสใน Android SDK ยังได้เลย
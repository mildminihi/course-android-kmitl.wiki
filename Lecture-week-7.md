Retrofit
ใช้ต่อกับเครือข่ายภายนอก
ตัวอย่างเช่น
* HttpsURLConnection (Official)
* Volley
* Retrofit + OKHttp
* Fast Android Networking

แต่แนะนำ Retrofit เพราะสามารถrun background ได้
ใน android เวลาเชื่อมต่อกับ server ภายนอกจะได้ Json,xml
json อ่า่นง่าย
เก็บข้อมุลเป็น key value

background process รันอยู่เบื้องหลัง รันทิ้งไว้พอถึงเวลาจะส่งข้อมูลมา

-เรียกผ่าน http get
การmap
> @GET("/getProfile")
>     Call<String> getProfile(@Query("user") String userName);


> Call<String> call = lazyinstagramApi.getProfile(userName);
>         call.enqueue(new Callback<String>() {
>             @Override
>             public void onResponse(Call<String> call, Response<String> response) {
>                 
>             }

>             @Override
>             public void onFailure(Call<String> call, Throwable t) {
> ///ถ้าเฟล
>             }
>         });

call.enqueue คอยรอว่ามีอะไรกลับมา

อย่าลืม permission

android ส่วนใหญ่พังเพราะโหลดรูปละเมมเต็ม

> allprojects {
> repositories {
> jcenter()
> mavenCentral()
> maven { url 'https://maven.google.com' }
> }
> }
เป็นการบอกว่าจะทำการดาวโหลด libery จาก เgoogle ที่ไหน

glide จัดการรูปที่แสดง

RecyclerView View ที่กลับมาใช้ใหม่ใช้ง่ายกว่า list view

## RecyclerView
ประกอบด้วย
* RecyclerView เป็นวิวหลัก
* Adapter เป็นตัวจัดการวิว
* ItemView เป็นวิวย่อย ที่แสดงแต่ละอัน

แก้Dependencisให้เป็น version เดียวกัน

กระบวนการสร้าง adapter


ปุ่มกดเปลี่ยน grid เป็นลิส เปลี่ยนลิสเป็น grid

### 4 keyword of the day
* Gson
* recycler view
* glide
* retofit
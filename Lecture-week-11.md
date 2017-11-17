Architecture Components

Lifecycle component LiveData
ViewModel Data persistence Room

App Architecture

Activity/Fragment  ---> ViewModel[LiveData] ---> Repository ---> Model || Remote Data Source 

* Activity การแสดงผล
* ViewModel ข้อมูล
* Repository ที่จัดเก็บข้อมูลมี่ 2 แบบหลักๆ 
* 1. Model :เก็บข้อมูลในเครื่อง SQLite แต่ปัจจุบันใช้ room ง่าย
* 2. Remote Data Source :ดึง API จากภายนอก
ViewModelProviders.of(this).get(CounterViewModel.class);
ViewModelProviders : เตรียมView ทั้งหมดให้
.get จากหน้าไหน

## วิธีการติดตั้ง และการตั้งค่า Jenkins

**Step 1 :** 
เปิด terminal แล้วพิมพ์คำสั่ง docker run -p 8080:8080 -p 50000:50000 jenkins/jenkins:lts
<br>

**Step 2 :**
เปิด browser และไปที่path http://localhost:8080/ 

**Step 3 :**
จากนั้นจะขึ้นหน้าให้เรา unlock Jenkins โดยใช้ **password** 

![unlock](https://raw.githubusercontent.com/dinodorinna/Assignment-1/main/image_jenkins/Unlock.png) <br>
 ซึ่งเราสามารถดู password ได้จาก log ใน terminal เมื่อกรอก password 

![password](https://raw.githubusercontent.com/dinodorinna/Assignment-1/main/image_jenkins/Password.png)<br>

เสร็จแล้วให้กดปุ่ม **Continue**
<br>

**Step 4 :** 
ทำการ Customize Jenkins โดยกดเลือก **Select plugins to install**

![customize](https://raw.githubusercontent.com/dinodorinna/Assignment-1/main/image_jenkins/Customize.png)
<br>

**Step 5 :** 
จากนั้นทำการเลือก plugins ที่ต้องการ 

![plugins](https://raw.githubusercontent.com/dinodorinna/Assignment-1/main/image_jenkins/Plugin.png)

 เมื่อเสร็จแล้วให้กดปุ่ม **install**
<br>


**Step 6 :** 
รอ Jenkins ลง plugins สักครู่

![waiting plugins](https://raw.githubusercontent.com/dinodorinna/Assignment-1/main/image_jenkins/GetStarted.png)
 <br>

**Step 7 :** 
Config path ที่ต้องการแล้วกดปุ่ม **Save and Finish**

![config url](https://raw.githubusercontent.com/dinodorinna/Assignment-1/main/image_jenkins/ConfigJenkinsURL.png)
 <br>

**Step 8 :** 
ติดตั้งสำเร็จ กดปุ่ม **Start using Jenkins**

![setup complete](https://raw.githubusercontent.com/dinodorinna/Assignment-1/main/image_jenkins/Ready.png)
 <br>

**Step 9 :** 
ทำการสร้าง Jenkins's Account เสร็จแล้วกดปุ่ม **Save and Continue**

![create account](https://raw.githubusercontent.com/dinodorinna/Assignment-1/main/image_jenkins/CreateUser.png)
 <br>

**Step 10 :** 
เมื่อทำการสร้าง Account สำเร็จจะ redirectไปยังหน้า Dashboard

![dashboard](https://raw.githubusercontent.com/dinodorinna/Assignment-1/main/image_jenkins/Jenkins_Dashboard.png)
 <br>

**Step 11 :** 

กดเลือก Manage Jenkins >> Manage Plugins จากนั้นค้นหา **Robot Framework plugin** แล้วกดติดตั้ง 

![robot plugin](https://raw.githubusercontent.com/dinodorinna/Assignment-1/main/image_jenkins/robotframework.png)
<br>

###### ***End***

Welcome to the pub-it.dev wiki!
สวัสดีครับ นี้คือ pub-it.dev วิกิ

สำหรับการรันโปรคเจค สามารถใช้ skaffold dev ได้เลยครับ **ผมใช้ minikube ไม่ได้สร้าง context ไปยัง cloude *

_pub-it.dev นั้นสามารถใช้โพสประกาศและสามารถตั้งเวลาให้ปิดได้ และ มีระบบตรวจสอบคำที่ไม่เหมาะสม_

_Note : ถ้าติดปัญหา HSTS firefox : change (about:config) network.stricttransportsecurity.preloadlist true => false, chrome press thisisunsafe_

เมื่อเปิด pub-it.dev จะเจอกับช่องแบบฟอร์มโพส

![](https://user-images.githubusercontent.com/80575125/111028177-9d257200-8427-11eb-8e67-1aa53bf2c738.png)



**#ทดสอบครั้งที่ 1 #**
โดยกรอกข้อมูล และ ตั้งเวลาไว้ 5 วิในการปิด ตัว service publish จะส่ง msg ไปที่ service check และ service exp ผ่านทาง NATS 

![](https://user-images.githubusercontent.com/80575125/111028182-a44c8000-8427-11eb-807c-d08a87b9c776.png)

_## แต่ react ไม่ได้เขียนให้ realtime ข้อมูลเราต้องกด refresh เพื่อดูข้อมูล_
![](https://user-images.githubusercontent.com/80575125/111029164-ba5d3f00-842d-11eb-837e-dacb28141224.png)




ตัวประกาศจะเป็นสีเขียว แสดงว่ายังไม่ปิดหรือ หมดเวลา และ เมื่อ service exp ตั้งเวลาและถึงเวลาปิดประกาศ ก็จะส่ง msg ไปบอก publish service

![](https://user-images.githubusercontent.com/80575125/111028182-a44c8000-8427-11eb-807c-d08a87b9c776.png)

แล้วกด refresh ออกครั้งที่นี้ประกาศจะเปลี่ยนเป็นปิด

![](https://user-images.githubusercontent.com/80575125/111028188-aca4bb00-8427-11eb-8226-b34afdf6740d.png)

**#ทดสอบครั้งที่ 2 #**

โดยกรอกข้อความที่ไม่เหมาะสมลงไป " LUV "

![](https://user-images.githubusercontent.com/80575125/111028195-b0384200-8427-11eb-9b52-d1b103e33788.png)

ตัว service check จะตรวจสอบพบคำไม่เหมาะสม และส่ง msg ไป service pushlish

![](https://user-images.githubusercontent.com/80575125/111028207-baf2d700-8427-11eb-939e-e9bf835ea542.png)

เมื่อ refresh จะพบกลับประกาศที่โดนแบน

![](https://user-images.githubusercontent.com/80575125/111028200-b3333280-8427-11eb-87d3-5078763afee0.png)

# _important Note ต้องขออภัยที่ผมอาจจะเขียนให้อ่านยากและซับซ้อน และ สำหรับ NATS นั้นสามารถศึกษาเพิ่มเติมจาก [https://nats.io/](https://nats.io/) และหากต้องการ implement ตัวรับส่งข้อมูลระหว่าง service ท่านอาจจะใช้ axios หรือ implement จาก Message queue ก็ได้ครับ _




![](https://user-images.githubusercontent.com/80575125/111029197-dcef5800-842d-11eb-87b2-f4e021d02a7d.png)
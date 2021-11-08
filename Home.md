### รายละเอียด Project
Projectจัดทำขึ้นเพื่อช่วยเหลือด้านการเก็บข้อมูลสินค้า ข้อมูลOrder และข้อมูลของCustomer ของโรงงานผลิตน้ำแข็ง รวมไปถึงอำนวยความสะดวกในการเรียกดูและตรวจสอบข้อมูล เช่นการสรุปยอดขายของสินค้าชนิดต่างๆ การติดตามสถานะของorder การสร้างbill

#Product
          
          * Personas
                    - Persona Staff
                      • Key Needs and Behaviors
                          • ใช้คอมพิวเตอร์เป็นประจำ
                      • Pain Points
                          • เนื่องจากเป็นโรงงานน้ำแข็ง เอกสารบางอย่างอาจเปียกได้ ทำให้เกิดความเสียหาย
                          • อาจหลงลืมข้อมูล
                    - Persona Owner
                      • Key Needs and Behaviors
                          • มีความเป็นระเบียบสูง
                      • Pain Points
                          • เมื่อต้องการที่จะเช็ค stock หรือ สรุปยอด ทำได้ยุ่งยาก
                          • เมื่อต้องการเปลี่ยนแปลงข้อมูลสินค้า เช่น ราคา ต้องกระจายข้อมูลให้พนักงานทุกคนทราบ แต่ข้อมูลอาจไม่ทั่วถึงหรือผิดเพี้ยนไปจากเดิม
          * UI Flow : [UI Flow](https://drive.google.com/file/d/1uHpErzxo-gW12buNCSSDxx-Rsmu6gd5A/view?usp=sharing)
          * อธิบายการทดสอบ ใช้ unit testing
                    - ใช้ JUnit ในการทดสอบฟังก์ชันในโมเดลของโปรแกรม โดยเราได้ทำการทดสอบเช่น การ Throw exception หลังจากที่ใส่ข้อมูล username หรือ password ในการเข้าสู่ระบบ                              
                      ผิดพลาดและการเพิ่มจำนวนหรือลดจำนวนของสินค้าใน Stock
                    - ใช้ JMeter ในการทดสอบประสิทธิภาพของซอฟต์แวร์ 
                    - ใช้ Jenkins ในการทำ CICD


#Process
          
          * Jira url : https://icefactory.atlassian.net/jira/software/projects/IC/boards/2


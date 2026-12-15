# DS514-515
Sleep Data set
# (หัวข้อ)

## 1. บทนำ (Introduction)
ปัจจุบัน ภาวะผิดปกติเกี่ยวกับการนอนหลับ (Sleep Disorder) เช่น โรคนอนไม่หลับ (Insomnia) และภาวะหยุดหายใจขณะหลับ (Sleep Apnea) กำลังเป็นปัญหาทางสุขภาพที่สำคัญและส่งผลกระทบโดยตรงต่อคุณภาพชีวิต ประสิทธิภาพการทำงาน รวมถึงเพิ่มความเสี่ยงต่อการเกิดโรคเรื้อรังในระยะยาว ซึ่งสาเหตุของภาวะดังกล่าวมักเกิดจากปัจจัยเสี่ยงหลายด้านที่สะสมร่วมกัน ทั้งในมิติของพฤติกรรมการใช้ชีวิตประจำวันและสภาวะทางสรีรวิทยา ได้แก่ ระยะเวลาการใช้หน้าจอก่อนนอน (Screen Time Before Bed) ที่รบกวนวงจรการหลับตามธรรมชาติ พฤติกรรมการดื่มกาแฟและแอลกอฮอล์ การรับประทานมื้ออาหารก่อนนอน (Meals Before Bed) ตลอดจนตัวชี้วัดทางสุขภาพอย่าง ระดับความดันโลหิต (Blood Pressure) ระดับความเครียด และช่วงอายุ

ดังนั้น การศึกษานี้จึงได้นำชุดข้อมูลพฤติกรรมการนอนและปัจจัยทางสุขภาพของกลุ่มประชากรตัวอย่างจำนวน 374 รายการ มาวิเคราะห์ความสัมพันธ์เชิงลึกระหว่างปัจจัยด้านพฤติกรรมและสุขภาพดังกล่าว เพื่อพัฒนาเป็นแบบจำลอง Machine Learning ประเภทการจำแนกประเภท (Supervised Classification) สำหรับทำนายความเสี่ยงในการเกิดภาวะผิดปกติเกี่ยวกับการนอนหลับ (Sleep Disorder) โดยมุ่งหวังให้แบบจำลองนี้เป็นเครื่องมือคัดกรองความเสี่ยงเบื้องต้น (Preliminary Screening) และสนับสนุนการวางแผนปรับเปลี่ยนพฤติกรรมการใช้ชีวิตของกลุ่มเป้าหมายได้อย่างแม่นยำและตรงจุด


---

## 2. วัตถุประสงค์ (Objectives)
เป้าหมายหลัก: ลดระยะเวลาการใช้หน้าจอก่อนนอนของกลุ่มคนวัยทำงานอย่างมีนัยสำคัญเพื่อยกระดับคะแนนคุณภาพการนอนหลับ
- S (Specific): ลดระยะเวลาการใช้หน้าจอก่อนนอน (Screen Time Before Bed) ของกลุ่มประชากรวัยทำงาน (อายุ 25-39 ปี) ซึ่งเป็นกลุ่มที่มี Screen Time สูงสุด
- M (Measurable): ลด Screen Time ก่อนนอนเฉลี่ยลงอย่างน้อย 20 นาที (จาก 73.85 นาที เหลือไม่เกิน 53.85 นาที หรือคิดเป็นลดลงประมาณ 27.1%) เพื่อเพิ่มคะแนนคุณภาพการนอนหลับเฉลี่ยจาก 7.06 เป็นไม่ต่ำกว่า 7.80/10 คะแนน
- A (Achievable): ปรับเปลี่ยนพฤติกรรมผ่านการกำหนดมาตรการ Digital Hygiene (เช่น การเปิด Do Not Disturb / Night Shift Mode และการงดใช้หน้าจอ 45 นาทีก่อนนอน)
- R (Relevant): มีความสัมพันธ์เชิงสถิติอย่างมีนัยสำคัญ โดย Screen Time มีความสัมพันธ์เชิงลบสูงกับคุณภาพการนอน ($r = -0.794, R^2 = 0.630$)
- T (Time-bound): บรรลุเป้าหมายภายในระยะเวลา 6 เดือนนับจากเริ่มดำเนินโครงการ

---

## 3. คำถามการวิจัยและสมมติฐาน
### 3.1 คำถาม (Questions)
- RQ1: ระดับความดันโลหิตตัวบน (Systolic) และตัวล่าง (Diastolic) ในช่วงใด ที่ทำให้ความเสี่ยงในการเกิดโรคเกี่ยวกับการนอนหลับอย่างชัดเจน?
- RQ2: การดื่มแอลกอฮอล์และกาแฟในปริมาณที่เพิ่มขึ้น ส่งผลให้ความเสี่ยงในการเกิดโรคเกี่ยวกับการนอนหลับพุ่งสูงขึ้นกี่เปอร์เซ็นต์?
- RQ3: ชั่วโมงการใช้หน้าจอก่อนนอน ส่งผลทำให้ชั่วโมงการนอนลดลง?
- RQ4: กลุ่มผู้ที่มีความเครียดระดับสูง (7–8 คะแนน) มีสัดส่วนการเกิดโรคเกี่ยวกับการนอนหลับสูงกว่ากลุ่มที่ความเครียดต่ำถึงปานกลาง (3–6 คะแนน) อย่างชัดเจนหรือไม่?


### 3.2 สมมติฐาน
พฤติกรรมการใช้ชีวิตและปัจจัยด้านสุขภาพ (เช่น ความดันโลหิต การดื่มกาแฟและแอลกอฮอล์ การใช้หน้าจอก่อนนอน และระดับความเครียด) มีความสัมพันธ์กับระยะเวลาการนอนหลับและแนวโน้มการเกิดภาวะผิดปกติเกี่ยวกับการนอนหลับ

---
## 4. Data Dictionary 
### ตัวแปรเป้าหมาย (Target Variable)
| Attribute | Description | Data Type | Valid Range / Example |
| :--- | :--- | :--- | :--- |
| Person ID | Person Identification Number | Ordinal | 1 - 347 |
| Gender | Gender of the person | Nominal | Male Female |
| Age | Age of the person | Ratio | 27 - 59 year |
| Sleep Duration | Number of hours the person sleeps (hours/day) | Ratio | 5.8 - 8.5 Hours |
| Quality of Sleep | Rating of sleep quality | Ordinal | 4 - 9 Level |
| Physical Activity Level | Physical activity (minutes/day) | Ratio | 30 - 90 Minute |
| Stress Level | Rating of stress level | Ordinal | 3 - 8 Level<br>1 - 3 ระดับต่ำ (Low Stress)<br>4 - 6 ระดับปานกลาง (Moderate Stress)<br>7 - 8 ระดับสูง (High Stress)<br>9 - 10 ระดับรุนแรงมาก (Severe / Extreme Stress) |
| BMI Category | The body Mass | Ratio | Normal OverweightObese |
| Blood Pressure | The blood pressure | Ratio | 115/75 - 142/92 |
| Heart Rate | The resting heart rate | Ratio | 65 - 86 bpm |
| Daily Steps | Number of steps (per day) | Ratio | 3000 - 10000 step |
| Sleep Disorder | Type of sleep | Nominal | Not Disorder (ภาวะปกติ)<br>Has Disoder (มีภาวะอาการที่เกี่ยวกับโรคนอนไม่หลับ)|
| Caffeine Intake | Number of caffeinated drinks consumed (cups/day) | Ratio | 0 - 5 cups/day |
| Alcohol Consumption | Number of alcoholic drinks consumed (drinks/week) | Ratio | 0 - 10 drinks/week |
| Screen Time Before Bed | Duration of screen usage before sleeping (minutes) | Ratio | 15 - 135 mins |
| Last Meal Before Bed | Time elapsed between last meal and bedtime (hours) | Ratio | 1.0 - 4.5 hours |

### 🎯 ตัวแปรเป้าหมาย (Target Variable)
* `Sleep Disorder` / `Disorder_Encoded` (Nominal / Binary): สถานะการเกิดโรคเกี่ยวกับการนอนหลับ (`1` = Has Disorder มีภาวะอาการที่เกี่ยวกับโรคนอนหลับ, `0` = Not Disorder ภาวะปกติ)

| Attribute | Description | Data Type | Valid Range / Example |
| :--- | :--- | :--- | :--- |
| `Sleep Disorder` | Type of sleep | Nominal | `Not Disorder` (ภาวะปกติ)<br>`Has Disorder` (มีภาวะอาการที่เกี่ยวกับโรคนอนไม่หลับ) |

### 📊 ตัวแปรอิสระ (Features)

| Attribute | Description | Data Type | Valid Range / Example |
| :--- | :--- | :--- | :--- |
| `Person ID` | Person Identification Number | Ordinal | `1 - 347` |
| `Gender` | Gender of the person | Nominal | `Male`, `Female` |
| `Age` | Age of the person | Ratio | `27 - 59` year |
| `Sleep Duration` | Number of hours the person sleeps (hours/day) | Ratio | `5.8 - 8.5` Hours |
| `Quality of Sleep` | Rating of sleep quality | Ordinal | `4 - 9` Level |
| `Physical Activity Level` | Physical activity (minutes/day) | Ratio | `30 - 90` Minute |
| `Stress Level` | Rating of stress level | Ordinal | `3 - 8` Level<br>• `1 - 3` ระดับต่ำ (Low Stress)<br>• `4 - 6` ระดับปานกลาง (Moderate Stress)<br>• `7 - 8` ระดับสูง (High Stress)<br>• `9 - 10` ระดับรุนแรงมาก (Severe / Extreme Stress) |
| `BMI Category` | The body Mass | Ratio *(Nominal/Ordinal)* | `Normal`, `Overweight`, `Obese` |
| `Blood Pressure` | The blood pressure | Ratio | `115/75 - 142/92` |
| `Heart Rate` | The resting heart rate | Ratio | `65 - 86` bpm |
| `Daily Steps` | Number of steps (per day) | Ratio | `3000 - 10000` step |
| `Caffeine Intake` | Number of caffeinated drinks consumed (cups/day) | Ratio | `0 - 5` cups/day |
| `Alcohol Consumption` | Number of alcoholic drinks consumed (drinks/week) | Ratio | `0 - 10` drinks/week |
| `Screen Time Before Bed` | Duration of screen usage before sleeping (minutes) | Ratio | `15 - 135` mins |
| `Last Meal Before Bed` | Time elapsed between last meal and bedtime (hours) | Ratio | `1.0 - 4.5` hours |


---

## 5. การวิเคราะห์ข้อมูลเชิงสำรวจ ( EDA)


---

## 6. Data preprocessing 
สรุปสิ่งที่ค้นพบจากการสำรวจข้อมูลเบื้องต้น:
* **การกระจายตัวของ Target (Class Balance):** ข้อมูลตัวแปรเป้าหมาย (Disorder_Encoded) ถูกแปลงให้อยู่ในรูปแบบตัวเลขเพื่อใช้ในการวิเคราะห์ (0 = ปกติ มี 58.60% และ 1 = มีภาวะผิดปกติเกี่ยวกับการนอนหลับ มี 41.40%)
* **ความสัมพันธ์ของตัวแปร (Correlation):** ระบุตัวแปรที่มีความสัมพันธ์กับตัวแปรเป้าหมายอย่างมีนัยสำคัญ
  <img width="1408" height="768" alt="image_62305bd8" src="https://github.com/user-attachments/assets/879e5a87-3292-4d0d-9fb2-4680e2b9dda3" />
* **ความผิดปกติของข้อมูล:** ระบุค่าว่าง (Missing Values) หรือค่าผิดปกติ (Outliers) ที่ตรวจพบ

**Draft
## 6. Data preprocessing

สรุปสิ่งที่ค้นพบจากการสำรวจข้อมูลเบื้องต้น:

* **การกระจายตัวของ Target (Class Balance):** สัดส่วนของกลุ่ม `Disorder_Encoded = 1` (มีภาวะโรคการนอนหลับ) คิดเป็น `XX%` และกลุ่ม `0` (ภาวะปกติ) คิดเป็น `XX%` *(เติมตัวเลขจริงจากชุดข้อมูล)*
* **ความสัมพันธ์ของตัวแปร (Correlation):** จากกราฟ Correlation Matrix พบตัวแปรที่มีความสัมพันธ์กับตัวแปรเป้าหมาย (`Disorder_Encoded`) อย่างมีนัยสำคัญ ดังนี้:
  * **ความสัมพันธ์เชิงบวก (Positive Correlation):** ค่าความดันโลหิตตัวล่าง `BP_Diastolic` (`r = 0.71`) และตัวบน `BP_Systolic` (`r = 0.69`) มีความสัมพันธ์ในระดับสูง รองลงมาคือปริมาณการดื่มแอลกอฮอล์ `Alcohol Consumption` (`r = 0.52`) และอายุ `Age` (`r = 0.43`)
  * **ความสัมพันธ์เชิงลบ (Negative Correlation):** ระยะห่างมื้ออาหารสุดท้ายก่อนนอน `Last Meal Before Bed` (`r = -0.39`), ระยะเวลาการนอน `Sleep Duration` (`r = -0.34`) และคุณภาพการนอน `Quality of Sleep` (`r = -0.31`)
  * **ความสัมพันธ์ระหว่างตัวแปรต้น (Multicollinearity):** ระยะเวลาการนอน (`Sleep Duration`) สัมพันธ์เชิงลบอย่างมากกับระดับกิจกรรมทางกาย (`r = -0.90`), คุณภาพการนอน (`r = -0.90`) และระดับความเครียด (`r = -0.81`)

*(วางรูปภาพ Correlation Matrix ที่นี่)*

* **ความผิดปกติของข้อมูลและการเตรียมข้อมูล (Data Cleaning):**
  * แยกคอลัมน์ `Blood Pressure` ออกเป็น `BP_Systolic` และ `BP_Diastolic` เพื่อให้อยู่ในรูปแบบตัวเลข
  * แปลงคอลัมน์เป้าหมาย `Sleep Disorder` เป็น `Disorder_Encoded` (`1` = Has Disorder, `0` = Not Disorder)
  * ตรวจสอบค่าว่าง (Missing Values) และค่าผิดปกติ (Outliers) *(ระบุรายละเอียดที่พบในโค้ด เช่น ไม่พบค่าผิดปกติที่ส่งผลกระทบต่อการวิเคราะห์)*



---
## 7. การพัฒนาโมเดล (Model Development)

### 7.1 การเตรียมข้อมูล (Data Preparation)


### 7.2 โมเดลที่ใช้ในการศึกษา

### 7.3 การประเมินประสิทธิภาพของโมเดล


---
## 8. ผลการทดลอง (Results)




---
## 9. สรุปผลการวิเคราะห์/ข้อเสนอแนะ


---
## 10. แหล่งที่มาของข้อมูล (Data Source)
- Dataset: Sleep Health and Lifestyle Dataset https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset
- Source: Kaggle, AI generate เพิ่มเติม 4 column คือ Caffeine Intake (cups/day), Alcohol Consumption (drinks/week), Screen Time Before Bed (mins), Last Meal Before Bed (hours)
- ข้อมูลถูกจัดเตรียมสำหรับงาน Classification


# DS514-515
Sleep Data set
# (หัวข้อ)

## 1. บทนำ (Introduction)
ปัจจุบัน ภาวะผิดปกติเกี่ยวกับการนอนหลับ (Sleep Disorder) เช่น โรคนอนไม่หลับ (Insomnia) และภาวะหยุดหายใจขณะหลับ (Sleep Apnea) กำลังเป็นปัญหาทางสุขภาพที่สำคัญและส่งผลกระทบโดยตรงต่อคุณภาพชีวิตและประสิทธิภาพการทำงาน ซึ่งสาเหตุของภาวะดังกล่าวมักเกิดจากปัจจัยเสี่ยงหลายด้านสะสมร่วมกัน ทั้งในมิติของพฤติกรรมการใช้ชีวิตประจำวันและสภาวะทางสรีรวิทยา ได้แก่ ระดับความดันโลหิต (Blood Pressure) พฤติกรรมการดื่มแอลกอฮอล์และคาเฟอีน ระยะเวลาการใช้หน้าจอก่อนนอน (Screen Time Before Bed) และระดับความเครียด (Stress Level)

ดังนั้น การศึกษานี้จึงได้นำชุดข้อมูลพฤติกรรมการนอนและปัจจัยทางสุขภาพของกลุ่มประชากรตัวอย่างจำนวน 374 ราย มาวิเคราะห์ความสัมพันธ์เชิงลึกและเปรียบเทียบแนวโน้มความเสี่ยงของปัจจัยด้านพฤติกรรมและสุขภาพดังกล่าว เพื่อหาความเชื่อมโยงที่ส่งผลต่อ ระยะเวลาการนอนหลับและโอกาสการเกิดภาวะผิดปกติเกี่ยวกับการนอนหลับ อันจะเป็นแนวทางในการคัดกรองความเสี่ยงเบื้องต้นและวางแผนปรับเปลี่ยนพฤติกรรมสุขภาพได้อย่างตรงจุด 

---

## 2. วัตถุประสงค์ (Objectives)
เป้าหมายหลัก: ลดระยะเวลาการใช้หน้าจอก่อนนอนของกลุ่มคนวัยทำงานอย่างมีนัยสำคัญเพื่อยกระดับคะแนนคุณภาพการนอนหลับ
- S (Specific): ศึกษาความสัมพันธ์และเปรียบเทียบความเสี่ยงของปัจจัย 4 ด้าน ได้แก่ ระดับความดันโลหิต การดื่มแอลกอฮอล์และคาเฟอีน ชั่วโมงการใช้หน้าจอก่อนนอน และระดับความเครียด ที่มีผลต่อการนอนหลับในกลุ่มตัวอย่างจำนวน 374 ราย
- M (Measurable): ระบุช่วงค่าความดันโลหิตที่เสี่ยงสูง คำนวณเปอร์เซ็นต์ความเสี่ยงที่เพิ่มขึ้นจากการบริโภคแอลกอฮอล์และคาเฟอีน วัดระดับการลดลงของชั่วโมงการนอนจากการใช้หน้าจอ และเปรียบเทียบสัดส่วนการเกิดโรคระหว่างกลุ่มความเครียดสูง (7–8 คะแนน) กับกลุ่มความเครียดต่ำถึงปานกลาง (3–6 คะแนน)
- A (Achievable): ดำเนินการวิเคราะห์ด้วยวิธีการทางสถิติและการสำรวจข้อมูล (Exploratory Data Analysis) จากชุดข้อมูลที่ผ่านการทำความสะอาดและเตรียมพร้อมสำหรับวิเคราะห์เรียบร้อยแล้ว (sleep_cleaned)
- R (Relevant): ผลลัพธ์ที่ได้ช่วยยืนยันสมมติฐานเรื่องอิทธิพลของพฤติกรรมการใช้ชีวิตและตัวชี้วัดทางสุขภาพ เพื่อนำไปใช้วางแผนป้องกันและลดความเสี่ยงของภาวะผิดปกติเกี่ยวกับการนอนหลับได้อย่างตรงจุด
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
### 5.1 การตรวจสอบโครงสร้างข้อมูลเบื้องต้น
ทำการสำรวจโครงสร้างและคุณภาพของชุดข้อมูลเบื้องต้นด้วยคำสั่ง `sleep.head()`, `sleep.shape`, `sleep.info()` และ `sleep.describe().round(2)` เพื่อตรวจสอบขนาดข้อมูล ประเภทตัวแปร ค่าสถิติพื้นฐาน และค่าว่าง (Missing Values)

<img width="1532" height="303" alt="Head+shpe" src="https://github.com/user-attachments/assets/d47248f4-94e0-43da-b11c-6314e4a24af2" />

<img width="415" height="371" alt="info" src="https://github.com/user-attachments/assets/ff58814f-9449-463e-8294-1d638e7e6cc3" />

<img width="1516" height="271" alt="describe" src="https://github.com/user-attachments/assets/a383e968-e995-44c3-b759-af723b8c3d7f" />

---

### 5.2 การวิเคราะห์และแสดงผลข้อมูลด้วยกราฟ (Data Visualization)
สร้างกราฟ **Boxplot** เพื่อตรวจสอบการกระจายตัวและค้นหาค่าผิดปกติ (Outliers) ของตัวแปรเชิงตัวเลขทั้ง 12 คอลัมน์ (ไม่รวม `Person ID`) โดยใช้เกณฑ์ `1.5 × IQR`

<img width="699" height="375" alt="QI1" src="https://github.com/user-attachments/assets/e3c05322-3277-4c82-8800-651e65defdaa" />


<img width="1081" height="656" alt="Boxplots" src="https://github.com/user-attachments/assets/8693f0f7-206d-4d59-8bc5-0d95e4ab20fe" />

---

### 5.3 สรุปผลการวิเคราะห์ EDA
จากการตรวจสอบชุดข้อมูลดิบจำนวน **374 แถว 17 คอลัมน์** ก่อนเข้าสู่กระบวนการทำความสะอาดข้อมูล (Data Cleaning) พบข้อสังเกตสำคัญดังนี้:

1. **การตรวจสอบค่าผิดปกติ (Outliers Detection):**
   * พบค่า Outlier ในตัวแปร **`Heart Rate`** จำนวน **15 จุด** (ค่าสูงสุดอยู่ที่ `86.0 bpm` เกินขอบเขตบนที่ `78.00 bpm`)
   * พบค่า Outlier ในตัวแปร **`Alcohol Consumption (drinks/week)`** จำนวน **1 จุด** (ค่าสูงสุดอยู่ที่ `10.0` เกินขอบเขตบนที่ `8.50`)
   * ตัวแปรตัวเลขอีก 10 คอลัมน์ที่เหลือไม่พบค่าผิดปกตินอกขอบเขตเกณฑ์ `1.5 × IQR`

2. **โครงสร้างข้อมูลและค่าว่างที่ต้องจัดการต่อในขั้นตอน Data Preprocessing:**
   * **`Blood Pressure`** ถูกจัดเก็บในรูปแบบข้อความ (`object` เช่น `126/83`) จำเป็นต้องแยกออกเป็น 2 คอลัมน์ตัวเลข ได้แก่ `BP_Systolic` และ `BP_Diastolic`
   * **`Sleep Disorder`** พบค่าว่าง (`NaN`) จำนวน **219 แถว** (คิดเป็น 58.56%) ซึ่งเกิดจากชุดข้อมูลดิบใช้คำว่า "None" แทนกลุ่มที่ไม่มีภาวะผิดปกติในการนอน ทำให้ไลบรารี Pandas ตีความว่าเป็นค่าว่าง (NaN) โดยอัตโนมัติ จึงจำเป็นต้องแปลงค่าให้ชัดเจนในขั้นตอนถัดไป          เพื่อป้องกันไม่ให้โมเดลเข้าใจผิดว่าเป็นข้อมูลที่สูญหาย

---

## 6. Data preprocessing 
สรุปสิ่งที่ค้นพบจากการสำรวจข้อมูลเบื้องต้น:
* **การกระจายตัวของ Target (Class Balance):** สัดส่วนของกลุ่ม `Disorder_Encoded = 1` (มีภาวะโรคการนอนหลับ) คิดเป็น `41.40%` และกลุ่ม `0` (ภาวะปกติ) คิดเป็น `58.60%`
* **ความสัมพันธ์ของตัวแปร (Correlation):** จากกราฟ Correlation Matrix พบตัวแปรที่มีความสัมพันธ์กับตัวแปรเป้าหมาย (`Disorder_Encoded`) อย่างมีนัยสำคัญ ดังนี้:
  * **ความสัมพันธ์เชิงบวก (Positive Correlation):** ค่าความดันโลหิตตัวล่าง `BP_Diastolic` (`r = 0.71`) และตัวบน `BP_Systolic` (`r = 0.69`) มีความสัมพันธ์ในระดับสูง รองลงมาคือปริมาณการดื่มแอลกอฮอล์ `Alcohol Consumption` (`r = 0.52`) และอายุ `Age` (`r = 0.43`)
  * **ความสัมพันธ์เชิงลบ (Negative Correlation):** ระยะห่างมื้ออาหารสุดท้ายก่อนนอน `Last Meal Before Bed` (`r = -0.39`), ระยะเวลาการนอน `Sleep Duration` (`r = -0.34`) และคุณภาพการนอน `Quality of Sleep` (`r = -0.31`)
  * **ความสัมพันธ์ระหว่างตัวแปรต้น (Multicollinearity):** ระยะเวลาการนอน (`Sleep Duration`) สัมพันธ์เชิงลบอย่างมากกับระดับกิจกรรมทางกาย (`r = -0.90`), คุณภาพการนอน (`r = -0.90`) และระดับความเครียด (`r = -0.81`)

<img width="1408" height="768" alt="image_62305bd8" src="https://github.com/user-attachments/assets/879e5a87-3292-4d0d-9fb2-4680e2b9dda3" />
  
* **ความผิดปกติของข้อมูล:**
  * แยกคอลัมน์ `Blood Pressure` ออกเป็น `BP_Systolic` และ `BP_Diastolic` เพื่อให้อยู่ในรูปแบบตัวเลข
  * แปลงคอลัมน์เป้าหมาย `Sleep Disorder` เป็น `Disorder_Encoded` (`1` = Has Disorder, `0` = Not Disorder)
  * ไม่พบค่าว่าง (Missing Values) ใน raw dataset แต่พบว่าค่า 'None' แทนคนไม่เป็นโรคในคอลัมน์ `Sleep Disorder` จำนวน 219 รายการ (58.60%) ถูกตีความเป็นค่า Missing Values จึงแทนที่ด้วย 'No Disorder' เพื่อให้โมเดลประมวลผลได้อย่างถูกต้อง และไม่พบค่าผิดปกติ (Outliers) ที่ส่งผลกระทบต่อการวิเคราะห์ เช่น ระยะเวลาการนอน (`Sleep Duration`) มีค่าอยู่ระหว่าง 5.8 ถึง 8.5 ชั่วโมง ซึ่งสอดคล้องกับพฤติกรรมการนอนของคนทั่วไป หรือ การบริโภคคาเฟอีนอยู่ที่ 1.93 แก้ว/วัน (สูงสุด 5 แก้ว/วัน) การบริโภคแอลกอฮอล์เฉลี่ยอยู่ที่ 2.71 แก้ว/สัปดาห์ (สูงสุด 10 แก้ว/สัปดาห์) ซึ่งไม่มีข้อมูลตัวเลขติดลบหรือตัวเลขที่สูงเกินจริง

 ### ตารางสรุปค่าสถิติพื้นฐาน (Descriptive Statistics)

**ส่วนที่ 1: อายุ คุณภาพการนอน กิจกรรมทางกาย และความเครียด**

| Metric | Person ID | Age | Sleep Duration | Screen Time Before Bed (mins) | Quality of Sleep | Physical Activity Level | Stress Level |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **count** | 374.00 | 374.00 | 374.00 | 374.00 | 374.00 | 374.00 | 374.00 |
| **mean** | 187.50 | 42.18 | 7.13 | 65.70 | 7.31 | 59.17 | 5.39 |
| **std** | 108.11 | 8.67 | 0.80 | 24.80 | 1.20 | 20.83 | 1.77 |
| **min** | 1.00 | 27.00 | 5.80 | 15.00 | 4.00 | 30.00 | 3.00 |
| **25%** | 94.25 | 35.25 | 6.40 | 46.25 | 6.00 | 45.00 | 4.00 |
| **50%** | 187.50 | 43.00 | 7.20 | 65.00 | 7.00 | 60.00 | 5.00 |
| **75%** | 280.75 | 50.00 | 7.80 | 85.00 | 8.00 | 75.00 | 7.00 |
| **max** | 374.00 | 59.00 | 8.50 | 135.00 | 9.00 | 90.00 | 8.00 |

**ส่วนที่ 2: สัญญาณชีพ พฤติกรรมการบริโภค และดัชนีมวลกาย**

| Metric | Heart Rate | Daily Steps | Caffeine Intake (cups/day) | Alcohol Consumption (drinks/week) | Last Meal Before Bed (hours) | BMI Code |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **count** | 374.00 | 374.00 | 374.00 | 374.00 | 374.00 | 374.00 |
| **mean** | 70.17 | 6816.84 | 1.93 | 2.71 | 2.83 | 0.45 |
| **std** | 4.14 | 1617.92 | 1.22 | 2.21 | 0.76 | 0.55 |
| **min** | 65.00 | 3000.00 | 0.00 | 0.00 | 1.00 | 0.00 |
| **25%** | 68.00 | 5600.00 | 1.00 | 1.00 | 2.50 | 0.00 |
| **50%** | 70.00 | 7000.00 | 2.00 | 2.00 | 3.00 | 0.00 |
| **75%** | 72.00 | 8000.00 | 3.00 | 4.00 | 3.50 | 1.00 |
| **max** | 86.00 | 10000.00 | 5.00 | 10.00 | 4.50 | 2.00 |

---
## 7. การพัฒนาโมเดล (Model Development)

### a. โมเดลที่ใช้ในการศึกษา

ในการศึกษานี้เลือกใช้โมเดล **Logistic Regression** (ผ่าน `Pipeline` ร่วมกับ `StandardScaler` เพื่อป้องกัน Data Leakage และแบ่งข้อมูลแบบ Stratified Train/Test ในสัดส่วน **80% ต่อ 20%**, `random_state=42`) โดยเปรียบเทียบระหว่าง:

* **Logistic Regression (Baseline):** โมเดลพื้นฐาน (`C=1.0`, `max_iter=2000`) สำหรับดูประสิทธิภาพเริ่มต้นและน้ำหนักเชิงเส้นของตัวแปรแต่ละตัว
* **Logistic Regression (Tuned C):** โมเดลที่ปรับจูนค่า Regularization (`C`, เช่น `C=0.01` จาก `GridSearchCV`) เพื่อควบคุมขนาดน้ำหนักของตัวแปรและลดความเสี่ยง Overfitting

#### โครงสร้างตัวแปรต้น ($X$) และตัวแปรเป้าหมาย ($y$)

* **ตัวแปรต้น ($X$ — 13 คอลัมน์):** ดึงมาจาก `sleep_cleaned` โดยลบคอลัมน์เป้าหมาย (`Sleep Disorder`, `Disorder_Encoded`) และคอลัมน์ที่ไม่ต้องการออก แล้วเลือกเฉพาะคอลัมน์ที่เป็นข้อมูลตัวเลข (`select_dtypes(include=['number'])`)

| กลุ่มตัวแปร | รายชื่อคอลัมน์ใน $X$ (13 คอลัมน์) |
| :--- | :--- |
| **ข้อมูลพื้นฐานและการนอน** | `Age`, `Sleep Duration`, `Quality of Sleep`, `Screen Time Before Bed (mins)` |
| **กิจกรรมและความเครียด** | `Physical Activity Level`, `Stress Level`, `Daily Steps` |
| **พฤติกรรมการบริโภค** | `Caffeine Intake (cups/day)`, `Alcohol Consumption (drinks/week)`, `Last Meal Before Bed (hours)` |
| **สัญญาณชีพ** | `Heart Rate`, `BP_Systolic`, `BP_Diastolic` |

* **ตัวแปรเป้าหมาย ($y$):** คอลัมน์ `sleep_cleaned['Disorder_Encoded']` (Binary Classification)
  * `0` = ปกติ (`No Disorder`)
  * `1` = มีความผิดปกติเกี่ยวกับการนอนหลับ (`Has Disorder`)

---

### b. การประเมินประสิทธิภาพของโมเดล

เนื่องจากเป็นงานจำแนกประเภทแบบ 2 คลาส (`0` vs `1`) บนข้อมูลด้านสุขภาพและการนอนหลับ จึงประเมินผลร่วมกันหลายเมตริกเพื่อดูทั้งความแม่นยำโดยรวมและประสิทธิภาพในการตรวจจับกลุ่มที่มีความผิดปกติ:

* **Accuracy:** สัดส่วนการทำนายถูกทั้งหมดเทียบกับข้อมูลทดสอบทั้งหมด
* **Precision:** จากตัวอย่างที่โมเดลทำนายว่าเป็น `1` (`Has Disorder`) ทายถูกจริงกี่สัดส่วน (ช่วยลด False Positive)
* **Recall (Sensitivity):** จากตัวอย่างที่เป็น `1` (`Has Disorder`) จริงทั้งหมด โมเดลจับได้กี่สัดส่วน (สำคัญมากในงานคัดกรองความเสี่ยงเพื่อลด False Negative)
* **F1-Score:** ค่าเฉลี่ยฮาร์มอนิกของ Precision และ Recall เพื่อดูสมดุลระหว่างความแม่นยำและความครอบคลุม
* **Confusion Matrix:** ตารางเปรียบเทียบผลทำนายกับค่าจริง (`TN`, `FP`, `FN`, `TP`)
* **ROC-AUC:** ความสามารถของโมเดลในการแยกแยะคลาส `0` และ `1` ออกจากกันจากค่าความน่าจะเป็นในทุกจุด Threshold
---
## 8. ผลการทดลอง (Results)

### 8.1 เปรียบเทียบที่เกณฑ์เริ่มต้น (`Threshold = 0.5`) บนชุดทดสอบ (75 คน)
* **Majority Class Baseline:** Accuracy **0.5856** (`219` จาก `374` คน)
* **Logistic Regression (Baseline / `C = 1.0`):** Test Accuracy **0.9200** (`TN = 40`, `FP = 4`, `FN = 2`, `TP = 29`)
* **Logistic Regression (Tuned `C = 0.01`):** Test Accuracy **0.9333** (`TN = 41`, `FP = 3`, `FN = 2`, `TP = 29`)

การปรับค่า Regularization (`C = 0.01`) ช่วยลด `FP` จาก `4` เหลือ `3` ราย และเพิ่ม `TN` จาก `40` เป็น `41` ราย ทำให้ความแม่นยำรวมเพิ่มขึ้นจาก **92.00%** เป็น **93.33%** ขณะที่ยังคงจำนวน `TP = 29` และ `FN = 2` เท่าเดิม

### 8.2 เปรียบเทียบที่เกณฑ์คัดกรอง (`Threshold = 0.4`) บนชุดทดสอบ (75 คน)

| Model | Threshold | TN (ปกติ & ทายว่าปกติ) | FP (ปกติ แต่ทายว่ามีความเสี่ยง) | FN (มีความเสี่ยง แต่ทายว่าปกติ) | TP (มีความเสี่ยง & ทายว่ามีความเสี่ยง) | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression (Baseline) | 0.4 | 38 | 6 | 2 | 29 | 89.33% | 82.86% | 93.55% | 0.8788 | 0.9677 |
| Logistic Regression (Tuned C=0.01) | 0.4 | 36 | 8 | 1 | 30 | 88.00% | 78.95% | 96.77% | 0.8696 | 0.9743 |

### 8.3 สรุปผลการทดลอง
* **Logistic Regression (Tuned `C = 0.01`)** ให้ความแม่นยำรวมสูงกว่า Baseline ที่เกณฑ์ `0.5` (**93.33%** เทียบกับ **92.00%**) และมีความสามารถในการแยกแยะคลาสสูงสุด (`ROC-AUC = 0.9743` ที่เกณฑ์ `0.4`)
* เมื่อปรับ `Threshold = 0.4` รุ่น `Tuned C=0.01` สามารถลดผู้มีความเสี่ยงที่ทายพลาด (`FN`) เหลือเพียง `1` ราย และได้ **Recall สูงถึง 96.77%** จึงเหมาะสำหรับงานคัดกรองความเสี่ยงด้านการนอนหลับที่ต้องการลดโอกาสพลาดกลุ่มเสี่ยง
* การตัดคอลัมน์เป้าหมายออกจาก `X` และใช้ `Pipeline` ที่มี `StandardScaler` ช่วยป้องกัน Data Leakage และทำให้ผลลัพธ์สะท้อนความสามารถของโมเดลบนข้อมูลจริงได้อย่างน่าเชื่อถือ



---
## 9. สรุปผลการวิเคราะห์/ข้อเสนอแนะ
## 9. สรุปผลการวิเคราะห์/ข้อเสนอแนะ

### 9.1 สรุปผลการวิเคราะห์
* **ความสัมพันธ์ของปัจจัยกับความผิดปกติในการนอนหลับ:** จากข้อมูล 374 คน (`No Disorder` 219 คน และ `Has Disorder` 155 คน) ตัวแปรที่มีความสัมพันธ์เชิงบวกกับภาวะผิดปกติในการนอนหลับเด่นชัด ได้แก่ ความดันโลหิต (`BP_Diastolic`, `BP_Systolic`), การดื่มแอลกอฮอล์ (`Alcohol Consumption`) และอายุ (`Age`) ขณะที่ระยะเวลานอน (`Sleep Duration`), คุณภาพการนอน (`Quality of Sleep`) และชั่วโมงก่อนนอนหลังมื้ออาหารล่าสุด (`Last Meal Before Bed`) มีความสัมพันธ์เชิงลบ
* **การป้องกัน Data Leakage:** การนำ `Disorder_Encoded` ใส่ไว้ในตัวแปรต้น (`X`) ทำให้เกิด Target Leakage และได้ความแม่นยำสูงผิดปกติ (`1.0000`) เมื่อนำออกและใช้ `Pipeline` ที่มี `StandardScaler` อยู่ภายใน โมเดลจึงเรียนรู้จากฟีเจอร์สุขภาพและการนอนหลับทั้ง 13 ตัวแปรได้อย่างสมเหตุสมผลและป้องกัน Scaling/Selection Leakage ได้ดี
* **การเปรียบเทียบ Logistic Regression (Baseline vs. Tuned C):**
  * ที่เกณฑ์เริ่มต้น (`Threshold = 0.5`) รุ่น **Tuned (`C = 0.01`)** ทำความแม่นยำบนชุดทดสอบได้ **0.9333** (`TN = 41, FP = 3, FN = 2, TP = 29`) สูงกว่า **Baseline (`C = 1.0`)** ที่ได้ **0.9200** (`TN = 40, FP = 4, FN = 2, TP = 29`) และชนะ Majority Class Baseline (`0.5856`) อย่างชัดเจน
  * เมื่อปรับเกณฑ์คัดกรองเป็น `Threshold = 0.4` รุ่น **Tuned (`C = 0.01`)** ช่วยลดผู้มีความเสี่ยงที่ทายพลาด (`FN`) เหลือเพียง `1` รายและเพิ่ม `TP` เป็น `30` ราย ได้ **Recall สูงถึง 96.77%** และ **ROC-AUC สูงสุดที่ 0.9743** (สูงกว่า Baseline ที่มี `Recall = 93.55%` และ `ROC-AUC = 0.9677`) แม้จะมี `FP` เพิ่มขึ้นเป็น `8` รายและ Accuracy อยู่ที่ `88.00%`

### 9.2 ข้อเสนอแนะ
* **การเลือกโมเดลและ Threshold ตามวัตถุประสงค์:** หากต้องการความแม่นยำโดยรวมในสภาวะเกณฑ์มาตรฐาน สามารถใช้ **Logistic Regression (Tuned C = 0.01)** ที่ `Threshold = 0.5` แต่หากใช้เป็นเครื่องมือคัดกรองเบื้องต้นที่เน้นไม่ให้พลาดผู้มีความเสี่ยง (`False Negative` ต่ำ) แนะนำให้ปรับ `Threshold` ลงมาที่ `0.4` เพื่อเพิ่มค่า `Recall`
* **การปรับปรุงข้อมูลและฟีเจอร์ในอนาคต:** ในชุดข้อมูลยังมีกลุ่ม `Heart Rate` (15 จุด) และ `Alcohol Consumption` (1 จุด) ที่อยู่นอกช่วง `1.5 × IQR` รวมถึงข้อมูลความผิดปกติในการนอนหลับที่รวมทั้ง `Sleep Apnea` และ `Insomnia` เข้าด้วยกัน หากมีข้อมูลเพิ่มเติมหรือแยกวิเคราะห์รายโรคเฉพาะเจาะจง จะช่วยให้เข้าใจปัจจัยเสี่ยงของแต่ละภาวะได้ละเอียดยิ่งขึ้น
* **การนำไปใช้งานจริง:** ควรใช้ผลทำนายจากโมเดลเป็นเพียงข้อมูลประกอบการคัดกรองเบื้องต้นร่วมกับการประเมินทางคลินิกหรือผู้เชี่ยวชาญด้านสุขภาพ ไม่ควรใช้แทนการวินิจฉัยทางการแพทย์โดยตรง

---
## 10. แหล่งที่มาของข้อมูล (Data Source)
- Dataset: Sleep Health and Lifestyle Dataset https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset
- Source: Kaggle, AI generate เพิ่มเติม 4 column คือ Caffeine Intake (cups/day), Alcohol Consumption (drinks/week), Screen Time Before Bed (mins), Last Meal Before Bed (hours)
- ข้อมูลถูกจัดเตรียมสำหรับงาน Classification


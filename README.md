# Final Project DS512/DS513 – DS514/DS515: Popcorn Shop Flagship Branch Selection & Sales Forecasting (2023–2025)

[![Open EDA in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/J-Jirarat/popcorn-sales-analytics/blob/main/notebooks/01_eda_and_branch_selection.ipynb)
[![Open Forecasting in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/J-Jirarat/popcorn-sales-analytics/blob/main/notebooks/02_sales_forecasting_lr.ipynb)

> **รายวิชา:** DS512/DS513 Data Analytics & DS514/DS515 Data Science
> **Repository:** `https://github.com/J-Jirarat/popcorn-sales-analytics` — กดปุ่ม **Open in Colab** ด้านบนแล้วเลือก **Runtime → Run all** เพื่อรันซ้ำได้ทันที (เมื่อตั้ง Repo เป็น Public)

### สมาชิกกลุ่ม (Team Members)

| ลำดับ | ชื่อ–นามสกุล | รหัสนักศึกษา | GitHub |
| :-: | :--- | :---: | :---: |
| 1 | น.ส.จิรารัตน์ จิตรอุดม | `69199160402` | [@J-Jirarat](https://github.com/J-Jirarat) |
| 2 | น.ส.เพ็ญภพ อบเชยเทศ | `69199160592` | [@ophenphop](https://github.com/ophenphop) |

---

## Executive Summary (What? → So what? → Now what?)

- **What? (ข้อเท็จจริงและตัวเลขหลัก)**
  - จากข้อมูลการขายครบ 3 ปี (`2023–2025`, `10,000` รายการ, `2,538` ลูกค้า, `1,096` วันทำการ) **Central Ladprao (พื้นที่ Ladprao, Q4)** เป็นผู้ชนะอันดับ 1 ด้วยยอดขายสุทธิสะสม **3,054,961.55 บาท** (เฉลี่ย **11,068.70 บาท/วัน**, Median **720 บาท/ออเดอร์** สูงสุดทุกสาขาแม้ตัด Top 1% Outlier) และอัตราเติบโตสะสม 3 ปีสูงสุด **+9.15% (CAGR +4.48%/ปี)** ขณะที่อัตราการซื้อซ้ำ 3 ปีของทั้ง 4 สาขาอยู่ในระดับใกล้เคียงกันมาก (`41.56%–42.10%` ต่างกันเพียง `0.54 pp`)
  - ด้านการพยากรณ์ยอดขายด้วย **Linear Regression** (แบ่งแบบ Chronological Split: Train `2023–2024` / Sealed Test `2025`, ป้องกัน Target & Temporal Leakage) พบว่า **ระดับรายสัปดาห์ (Pooled 4-Branch Weekly, `n = 166`)** เป็นระดับที่เหมาะสมที่สุด โดยโมเดล **Ridge ($\alpha = 1.0$)** ทำได้ **`MAE = 8,973` บาท**, **`RMSE = 11,725` บาท**, **`Test R² = 0.620`** (ใกล้เคียง `Train R² = 0.632` ไม่เกิด Overfitting) และเมื่อพยากรณ์เฉพาะสาขาผู้ชนะ **Ladprao ปี 2025** ทำได้ **`MAE = 9,477` บาท/สัปดาห์** (ลดความคลาดเคลื่อนลง **37.3%** จาก Baseline)
- **So what? (ความหมายเชิงธุรกิจและรากเหง้าปัญหา)**
  - ลูกค้า **85.0%** (`2,158 / 2,538` ราย) ซื้อป๊อปคอร์นข้ามพื้นที่ 2–4 สาขา สะท้อนว่าความภักดีเกิดจาก **แบรนด์ (Brand-driven)** มากกว่าติดพื้นที่ ข้อได้เปรียบชี้ขาดจึงอยู่ที่ **กำลังซื้อและมูลค่าต่อบิลของพื้นที่ Ladprao**
  - โปรโมชัน **Double Day (ลด 5%)** ไม่ช่วยเพิ่มยอดขายรวมรายวัน (`8,598` บาท/วัน เทียบวันปกติ `9,721` บาท/วัน, ลดลง `11.6%`) และต้องระวัง **Seasonality Confounding** เนื่องจาก Ladprao เปิดขายเฉพาะ Q4 (ช่วงเทศกาล) ตลอด 3 ปี
- **Now what? (ข้อเสนอแนะที่นำไปปฏิบัติได้)**
  1. **คัดเลือก Central Ladprao เป็นสาขาหลักเป้าหมาย** พร้อมตั้งจุดเช็กผล (Gate Review) ในไตรมาสแรกที่เปิดนอกช่วง Q4 เพื่อยืนยันว่ายอดขายไม่พึ่งพาเฉพาะเทศกาลปลายปี
  2. **เลิกเน้นส่วนลดราคาแบบเหวี่ยงแห (5% Double Day)** แล้วเปลี่ยนเป็นกลยุทธ์เพิ่มปริมาณต่อบิล (Bundle / Upsell จาก 300g → 500g–800g และ Corporate/Bulk Order Program)
  3. **ใช้โมเดล Pooled Weekly Ridge เป็นแผนพยากรณ์ตั้งต้นรายสัปดาห์** สำหรับวางแผนวัตถุดิบและพนักงาน ควบคู่ **Safety Stock (±1 RMSE ≈ ±13,000 บาท/สัปดาห์)** เพื่อรองรับคำสั่งซื้อเหมา (10–35 ถุง) ที่เกิดแบบสุ่ม

---

## 1. โจทย์ทางธุรกิจ (SMART Objectives), การต่อยอดในวิชา DS514–515 & เครื่องมือที่ใช้

โปรเจกต์นี้ต่อยอดจากชุดข้อมูลการขายจำลองตลอด 3 ปี (`2023–2025`, `10,000` ออเดอร์, `2,538` ลูกค้า, `1,096` วันทำการ) โดยเชื่อมกรอบ **Business SMART (DS512–513)** เข้ากับการวิเคราะห์เชิงลึกและสร้างโมเดล **Machine Learning (DS514–515)** ดังนี้:

| SMART | เป้าหมายทางธุรกิจของทีม (Popcorn Shop สาขาลาดพร้าว) | การต่อยอดในมิติวิชา DS514–515 (Data Science & ML) |
| :--- | :--- | :--- |
| **S — Specific** | เปิดร้าน Popcorn แบบถาวร 1 สาขาที่ **Central Ladprao** โดยนำข้อมูลจาก Pop-up ทั้ง 4 สาขามากำหนดสินค้า ราคา และแผนสต็อก เพื่อสร้างยอดขายต่อเนื่องและฐานลูกค้าประจำ | ตรวจสอบเชิงสถิติเพื่อยืนยันทำเลผู้ชนะ (**Central Ladprao**), วิเคราะห์ Product Mix & ราคา/โปรโมชัน (Top 3 รสชาติ, Upsell `300g → 800g`, ทดสอบ Double Day ด้วย Welch t-Test) และสร้างโมเดล **Linear Regression (Pooled Weekly Ridge)** สำหรับแผนสต็อกรายสัปดาห์ |
| **M — Measurable** | ตั้งเป้าให้ยอดขายสุทธิเฉลี่ยต่อวันเปิดขายใน 6 เดือนแรกสูงกว่าฐาน Pop-up ลาดพร้าวที่ปรับฤดูกาลแล้วอย่างน้อย **10%** และให้กำไรจากการดำเนินงานระดับสาขาเป็นบวกต่อเนื่องในเดือนที่ 4–6 พร้อมติดตามจำนวนลูกค้าและอัตราซื้อซ้ำทุกเดือน | กำหนดฐานวัดผลจริงจากข้อมูล (`11,068.70 บาท/วัน` [Q4] เทียบค่าเฉลี่ยรวม `9,683.73 บาท/วัน` สำหรับปรับฤดูกาล, ฐาน Repeat Rate 3 ปี `41.56%`) และตั้งเกณฑ์ ML ลด **MAE** ดีกว่า Baseline ≥ **25%** บน Sealed Test ปี 2025 *(ผลจริงลดได้ **35.7%** รวมทุกสาขา / **37.3%** เฉพาะลาดพร้าว)* — *หมายเหตุ: ชุดข้อมูลมีเฉพาะฝั่งรายได้ (ไม่มีต้นทุน/ค่าเช่า) จึงส่งต่อยอดพยากรณ์รายได้เพื่อใช้คำนวณกำไรต่อ* |
| **A — Achievable** | ยอดขายสะสมและแนวโน้มการเติบโตเป็นหลักฐานเบื้องต้นที่สนับสนุนการเลือกทำเล แต่ต้องตรวจสอบว่ายอดขายคาดการณ์รองรับค่าเช่า พนักงาน วัตถุดิบ และค่าใช้จ่ายร้านถาวรได้ รวมถึงกำลังผลิตเพียงพอ โดยทดสอบกรณียอดขายต่ำกว่าแผนก่อนยืนยันเป้าหมาย | ยืนยันความเป็นไปได้ด้วยยอดขายสะสม (`3.05 ล้านบาท`) และ CAGR (`+4.48%/ปี`) พร้อมส่งมอบ **กรอบความเสี่ยงขาลง (Downside Scenario)** จากความคลาดเคลื่อนของโมเดล (`-1 RMSE ≈ -13,044 บาท/สัปดาห์`) เพื่อใช้ทดสอบกรณียอดขายต่ำกว่าแผนก่อนตัดสินใจลงทุน |
| **R — Relevant** | สอดคล้องกับเป้าหมายเปลี่ยนจากการหมุนเวียน Pop-up มาเป็นร้านหลักที่ลูกค้ากลับมาซื้อได้สม่ำเสมอ ใช้จุดขายถาวรสร้างความสัมพันธ์กับลูกค้า และพัฒนารายได้พร้อมความสามารถในการทำกำไร | พิสูจน์จากข้อมูลว่าลูกค้ากว่า **85.0%** (`2,158 / 2,538` ราย) ตามซื้อข้ามพื้นที่ 2–4 สาขา สะท้อนศักยภาพฐานลูกค้าแบรนด์ในการต่อยอดสู่ร้านหลักถาวร |
| **T — Time-bound** | เปิดร้านภายใน **90 วัน** นับจากอนุมัติแผนและงบลงทุน ติดตามผลรายเดือน ประเมินเบื้องต้นเมื่อครบ **3 เดือน** และประเมินผลตามเป้าหมายเมื่อครบ **6 เดือน** หลังเปิดร้าน | สนับสนุนการตั้ง **Gate Review ครบ 3 เดือนแรก** (ช่วงนอก Q4) และประเมินซ้ำครบ **6 เดือน** เพื่อเก็บข้อมูลครบฤดูกาลและปลดล็อกข้อจำกัด Seasonality Confounding จากการเปิดเฉพาะ Q4 ในอดีต |

### เครื่องมือที่ใช้ (Tools Used)

- **Data Preparation & Initial Exploration:** Microsoft Excel / Power Query
- **Programming & Cloud Execution:** Python 3 บน **Google Colab**
- **Data Analysis & Visualization:** `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`
- **Machine Learning & Diagnostics:** `scikit-learn` (`Pipeline`, `StandardScaler`, `LinearRegression`, `Ridge`, `Lasso`, `TimeSeriesSplit`, `learning_curve`), `statsmodels` (`OLS`, `VIF`, `Cook's Distance`)
- **Version Control & Reporting:** GitHub (`README.md` + Reproducible Colab Notebooks)

```text
popcorn-sales-analytics/
├── README.md                                 # รายงานหลักสำหรับส่งบน GitHub
├── requirements.txt                          # รายชื่อ Python libraries
├── data/
│   ├── raw/PopcornShop_Original.xlsx         # ไฟล์ Excel ต้นฉบับ (ห้ามแก้ไข)
│   └── processed/
│       ├── sales_data_raw.csv                # ชีต SalesData ดิบ (10,000 แถว)
│       └── sales_data.csv              # ข้อมูลการขายที่พร้อมใช้วิเคราะห์ (10,000 แถว)
├── notebooks/
│   ├── 01_eda_and_branch_selection.ipynb     # Data Quality Audit, Correlation, EDA & Branch Selection
│   └── 02_sales_forecasting_lr.ipynb         # Granularity Comparison, Feature Correlation & Linear Regression
└── figures/                                  # กราฟประกอบรายงาน (SVG/PNG)
```

### 1.1 Data Dictionary (ครบทุกคอลัมน์ — 21 คอลัมน์ต้นฉบับ + 10 ตัวแปรที่สร้างเพิ่ม)

#### ตาราง A: คอลัมน์ต้นฉบับทั้งหมดใน `sales_data.csv` (`10,000` แถว × `21` คอลัมน์)

| # | ชื่อคอลัมน์ (Column) | ชนิดข้อมูล | ค่าที่เป็นไปได้ / ช่วงค่า (`nunique`) | คำอธิบาย | บทบาทใน EDA / ML |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | `Source.Name` | Text | ชื่อไฟล์รายปี `Y2023`–`Y2025` (`3`) | ชื่อไฟล์ต้นทางที่รวมข้อมูลเข้ามา | ตัดออกก่อนวิเคราะห์ (Metadata) |
| 2 | `Order ID` | String | `ORD0000001`–`ORD0010000` (`10,000`) | รหัสใบสั่งซื้อที่ไม่ซ้ำกัน (Primary Key) | ใช้นับจำนวนออเดอร์และตรวจข้อมูลซ้ำ (ตัดออกก่อน ML) |
| 3 | `Order Date` | Date | `2023-01-01` ถึง `2025-12-31` (`1,096` วัน) | วันที่ทำรายการขาย | ใช้เรียงเวลา, ตรวจ Date Spine และแบ่ง Train/Test |
| 4 | `Year` | Integer | `2023`, `2024`, `2025` (`3`) | ปีปฏิทินที่เกิดรายการขาย | ใช้คำนวณ YoY/CAGR และแปลงเป็น `year_num` |
| 5 | `Month` | Categorical | `Jan`–`Dec` (`12`) | เดือนที่เกิดรายการขาย | ใช้รวมยอดรายเดือนเพื่อเทียบ Granularity |
| 6 | `Date` | Integer | `1`–`31` (`31`) | วันที่ของเดือน | ข้อมูลวันตามปฏิทิน |
| 7 | `Customer ID` | String | `CUS00001`–`CUS02538` (`2,538`) | รหัสประจำตัวลูกค้าที่ไม่ซ้ำกัน | ใช้คำนวณ **Repeat Purchase Rate** (Entity Key) |
| 8 | `Customer Name` | Categorical | 30 ชื่อ (เช่น `Anan`, `Bank`, `Mint`) | ชื่อจริงลูกค้า (ซ้ำกันข้ามรหัสลูกค้าได้) | ไม่ใช้ระบุตัวตน / ตัดออกก่อน ML (PII) |
| 9 | `Customer Surname` | Categorical | 25 นามสกุล (เช่น `Boonmee`, `Lertchai`) | นามสกุลลูกค้า (ซ้ำกันข้ามรหัสลูกค้าได้) | ไม่ใช้ระบุตัวตน / ตัดออกก่อน ML (PII) |
| 10 | `Popcorn Bag Size` | Ordinal | `300g`, `500g`, `800g`, `1000g` (`4`) | ขนาดบรรจุของถุงป๊อปคอร์น | ใช้วิเคราะห์ Product Mix และแปลงเป็น `Bag_Weight_g` |
| 11 | `Popcorn Taste` | Nominal | 9 รสชาติ (`Choco`, `Mala`, `Paprika`, `Plain`, `Salty`, `Strawberry`, `Sweet Caramel`, `SweetCorn`, `Truffle`) | รสชาติป๊อปคอร์นที่ลูกค้าสั่งซื้อ | ใช้วิเคราะห์ Product Mix (Top 3 สร้างรายได้ >50%) |
| 12 | `Volume (Bag)` | Integer | `1`–`35` ถุง/บิล (`33`) | จำนวนถุงที่ซื้อในบิลนั้น | วิเคราะห์พฤติกรรมบิลเหมา (**ห้ามใช้ทำนายงวดเดียวกัน = Target Leakage**) |
| 13 | `Province` | Constant | `Bangkok` (`1`) | จังหวัดที่ตั้งร้าน | ค่าคงที่ (Zero-Variance) — ตัดออกก่อน ML |
| 14 | `Store` | Nominal | `Siam Paragon`, `Dusit Central Park`, `Central Rama9`, `Central Ladprao` (`4`) | ชื่อศูนย์การค้าที่เปิด Pop-up Store | คู่ 1:1 กับ `Area` ใช้อ้างอิงชื่อสาขา |
| 15 | `Area` | Nominal | `Siam` (Q1), `Silom` (Q2), `Ratchada` (Q3), `Ladprao` (Q4) (`4`) | พื้นที่ตั้งสาขาที่หมุนเวียนไตรมาสละ 1 แห่ง | ใช้คัดเลือกสาขาหลัก และทำ One-Hot Encoding ใน ML |
| 16 | `Double Day Flag` | Binary | `No` (9,689 แถว), `Yes` (311 แถว) (`2`) | ตัวบ่งชี้วันแคมเปญ Double Day (เช่น 1.1, 2.2) | ใช้ทำ Welch t-Test และเป็น Feature (`has_dd`) ใน ML |
| 17 | `Price (THB)/Bag` | Numeric | `120`–`599` บาท/ถุง (`12`) | ราคาป้ายต่อถุงก่อนหักส่วนลด | สัมพันธ์กับขนาดถุง (`r = 0.98`), ใช้วิเคราะห์ราคา |
| 18 | `Sales Revenue (THB)` | Numeric | `120`–`19,767` บาท (`187`) | ยอดขายก่อนหักส่วนลด (`Volume × Price`) | ตรวจความถูกต้องสูตร (**ห้ามใช้เป็น X = Target Leakage**) |
| 19 | `Discount` | Numeric | `0.00` (0%) หรือ `0.05` (5%) (`2`) | อัตราส่วนลดที่ได้รับ (สัมพันธ์ 1:1 กับ `Double Day Flag`) | Collinear 100% กับ `Double Day Flag` — เลือกใช้เพียงตัวเดียว |
| 20 | `Net Price (THB)/Bag` | Numeric | `114`–`599` บาท/ถุง (`24`) | ราคาสุทธิต่อถุงหลังหักส่วนลด (`Price × (1 - Discount)`) | ตรวจความถูกต้องสูตร (ใช้ร่วมวิเคราะห์ราคาสุทธิ) |
| 21 | `Net Sales Revenue (THB)` | Numeric | `114`–`19,767` บาท (`249`) | ยอดขายสุทธิหลังหักส่วนลด (`Volume × Net Price`) | **ตัวแปรเป้าหมายหลัก (`y`)** ทั้งการคัดเลือกสาขาและพยากรณ์ยอดขาย |

#### ตาราง B: ตัวแปรที่สร้างเพิ่มในขั้นตอน Feature Engineering (Notebooks 01–02)

| # | ชื่อตัวแปร (Engineered) | ชนิดข้อมูล | ค่าที่เป็นไปได้ / สูตรคำนวณ | สร้างในไฟล์ | บทบาทในการวิเคราะห์ / พยากรณ์ |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 1 | `Quarter` | Categorical / Int | `Q1`–`Q4` (หรือ `1`–`4`) จาก `Order Date` | NB01, NB02 | จัดกลุ่มรอบหมุนเวียนสาขาและสร้างดัชนีสัปดาห์ในไตรมาส |
| 2 | `Bag_Weight_g` | Integer (`Int64`) | `300`, `500`, `800`, `1000` (สกัดตัวเลขจาก `Popcorn Bag Size`) | NB01, NB02 | วิเคราะห์ Correlation ระดับออเดอร์ (Pearson vs. Spearman) |
| 3 | `Double_Day_01` / `is_dd` | Binary (`0/1`) | `1` เมื่อ `Double Day Flag == "Yes"`, อื่น ๆ `0` | NB01, NB02 | แปลงแฟล็กแคมเปญเป็นตัวเลขสำหรับ Correlation & Aggregation |
| 4 | `year_num` | Integer | `0` (2023), `1` (2024), `2` (2025) = `Year - 2023` | NB02 | ตัวแปรต้น (`X`) แทนแนวโน้มการเติบโตตามปี |
| 5 | `week_in_q` | Integer | `1`–`14` (ลำดับสัปดาห์ภายในไตรมาสของสาขานั้น) | NB02 | ตัวแปรต้น (`X`) จับแนวโน้มต้น–กลาง–ปลายไตรมาส |
| 6 | `n_days` | Integer | `1`–`7` (จำนวนวันเปิดทำการจริงในสัปดาห์นั้น) | NB02 | ตัวแปรต้น (`X`) สำคัญสุด ปรับฐานสัปดาห์ต้น/ปลายไตรมาสที่เปิดไม่ครบ 7 วัน |
| 7 | `has_dd` | Binary (`0/1`) | `1` หากสัปดาห์นั้นมีวัน Double Day อย่างน้อย 1 วัน | NB02 | ตัวแปรต้น (`X`) ทดสอบผลกระทบของสัปดาห์ที่มีแคมเปญ |
| 8 | `area_Siam` | Binary (`0/1`) | One-Hot (`1` = Siam; Reference = `Silom`) | NB02 | ตัวแปรต้น (`X`) แทนฐานยอดขายสาขา Siam เทียบ Silom |
| 9 | `area_Ratchada` | Binary (`0/1`) | One-Hot (`1` = Ratchada; Reference = `Silom`) | NB02 | ตัวแปรต้น (`X`) แทนฐานยอดขายสาขา Ratchada เทียบ Silom |
| 10 | `area_Ladprao` | Binary (`0/1`) | One-Hot (`1` = Ladprao; Reference = `Silom`) | NB02 | ตัวแปรต้น (`X`) แทนฐานยอดขายสาขา Ladprao เทียบ Silom |

---

## 2. Data Quality Audit & Cleaning Decisions

จากการตรวจสอบตาม Golden EDA Sequence (`Step 1 → Step 4 → Step 2`) พบประเด็นสำคัญและบันทึกการตัดสินใจดังนี้:

| รายการตรวจสอบ | สิ่งที่ตรวจพบ | การจัดการ (Cleaning Decision) |
| :--- | :--- | :--- |
| **ขนาดและความครบถ้วน** | `10,000` แถว × `21` คอลัมน์ (`2023-01-01` ถึง `2025-12-31`), `Null = 0`, `Duplicate Order ID = 0`, `Missing Calendar Days = 0` (ครบ `1,096` วัน) | คงข้อมูลครบทุกแถว และแปลง `Order Date` เป็นชนิด `datetime` + แยก `Quarter` และ `Bag_Weight_g` |
| **Customer Identifier** | มี `Customer ID` ไม่ซ้ำ **2,538 ราย** แต่ `Customer Name` มีเพียง 30 ชื่อ / `Surname` 25 นามสกุล (ชื่อซ้ำข้าม ID) | ใช้ `Customer ID` เท่านั้นในการคำนวณ Repeat Rate และตัดชื่อ-นามสกุลออกก่อนทำ ML |
| **Collinearity & Zero-Variance** | `Double Day Flag` และ `Discount` สัมพันธ์กัน 1:1 (`No = 0%`, `Yes = 5%`); `Province` มีค่าเดียวคือ `Bangkok` | เลือกใช้เพียง `Double Day Flag` และตัด `Province`, `Source.Name`, `Order ID` ก่อนเทรนโมเดล |
| **Outliers vs. Skewness** | `Net Sales Revenue` เบ้ขวาสูง (`Skew = 4.13`, IQR Outliers `8.3%`, Modified Z-score `8.6%`) สูงสุด `19,767` บาท (`35` ถุง) | เป็น **Real Bulk Orders** ไม่ใช่ Data Error จึง **ไม่ลบทิ้ง** แต่ตรวจสอบควบคู่ Median และยอดขายหลังตัด Top 1% |
| **Formula Integrity** | ตรวจ `Volume × Price`, `Price × (1 - Discount)`, `Volume × Net Price` | ค่าคลาดเคลื่อนสูงสุด `0.000000` (ถูกต้อง 100%) |

```python
# ตัวอย่างโค้ดเตรียมข้อมูลและสร้างตัวแปรพื้นฐาน (Notebook 01)
df = df.drop(columns=["Source.Name"], errors="ignore")
df["Order Date"] = pd.to_datetime(df["Order Date"], errors="coerce")
df["Quarter"] = "Q" + df["Order Date"].dt.quarter.astype("Int64").astype(str)
df["Bag_Weight_g"] = df["Popcorn Bag Size"].astype(str).str.extract(r"(\d+)")[0].astype("Int64")
```

### 2.1 Correlation Analysis (Transaction Level, `n = 10,000`)

ตรวจสอบความสัมพันธ์กับ `Net Sales Revenue (THB)` ทั้งแบบ **Pearson (เชิงเส้น)** และ **Spearman (เชิงอันดับ — ทนทานต่อ Outlier บิลเหมา)** จาก Notebook 01:

- **`Volume (Bag)` (`Pearson r = +0.86`, `Spearman ρ = +0.87`):** ปัจจัยหลักที่ขับเคลื่อนมูลค่าต่อบิล แต่ **ไม่นำมาใช้ทำนายยอดขายในงวดเดียวกัน** เพื่อป้องกัน Target Leakage
- **`Bag_Weight_g` และ `Price (THB)/Bag` (`Pearson r = +0.41 / +0.42` → `Spearman ρ = +0.54 / +0.55`):** ค่า Spearman พุ่งสูงกว่า Pearson ชัดเจน สะท้อนว่าในกลุ่มลูกค้าทั่วไป (เมื่อลดอิทธิพลบิลเหมา) การขยับขนาดถุงเป็น 500g–800g ช่วยดันยอดต่อบิลได้ดีมาก (Upsell Opportunity)
- **`Double_Day_01` และ `Discount` (`r = -0.01 / -0.00`):** แทบไม่มีความสัมพันธ์กับการเพิ่มยอดต่อบิล สอดคล้องกับผล Welch t-Test
- **Multicollinearity Check:** `Bag_Weight_g ↔ Price` (`r = 0.98`) และ `Double_Day_01 ↔ Discount` (`r = 1.00`) ยืนยันว่าควรเลือกใช้เพียงตัวแทนเดียว
- *โทนสีกราฟความร้อน (`cmap="RdBu"`):* **สีฟ้าเข้ม = สัมพันธ์เชิงบวกสูง (ดี)** · สีขาว = ไม่สัมพันธ์ (`0`) · **สีแดง = สัมพันธ์เชิงลบ/สวนทาง (แย่)**

![Transaction-Level Correlation Matrix Pearson vs Spearman](figures/01b_correlation_heatmap.svg)

---

## 3. การวิเคราะห์คัดเลือกสาขาหลัก (Flagship Branch Selection)

### ตารางสรุป 3 ปัจจัยตัดสินใจหลักตลอดระยะเวลา 3 ปี (2023–2025)

| พื้นที่ (Area) | สาขา (Store) | ไตรมาส | ยอดขายสุทธิรวม 3 ปี (THB) | ยอดขายเฉลี่ย/วัน (THB) | Median/บิล (THB) | ยอดขายตัด Top 1% (THB) | ซื้อซ้ำ 3 ปี (%) | กลับมาซื้อข้ามปี (%) | ซื้อซ้ำในไตรมาส (%) | เติบโตสะสม 3 ปี (%) | CAGR 3 ปี (%) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ladprao** | **Central Ladprao** | **Q4** | **3,054,961.55** | **11,068.70** | **720.0** | **2,777,268.55** | 41.56% | 31.50% | 15.67% | **+9.15%** | **+4.48%** |
| **Siam** | Siam Paragon | Q1 | 2,702,689.75 | 9,973.02 | 600.0 | 2,466,972.75 | 41.76% | **32.26%** | 15.21% | +0.73% | +0.37% |
| **Ratchada** | Central Rama9 | Q3 | 2,569,068.35 | 9,308.22 | 599.0 | 2,329,511.35 | **42.10%** | 30.52% | **16.11%** | +4.83% | +2.38% |
| **Silom** | Dusit Central Park | Q2 | 2,286,647.90 | 8,376.00 | 540.0 | 2,097,190.90 | 41.84% | 30.25% | 15.81% | +4.51% | +2.23% |

![Net Sales Revenue by Branch Across 3 Years](figures/01_branch_yearly_sales.svg)

### Weighted Decision Matrix & Sensitivity Analysis

| รูปแบบการถ่วงน้ำหนัก (Sales / Repeat / CAGR) | Ladprao | Ratchada | Siam | Silom | ผู้ชนะ (Winner) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Balanced (33.3 / 33.3 / 33.3)** | **66.7** | 61.2 | 32.3 | 32.2 | **Ladprao** |
| **Sales-Led (40 / 30 / 30)** | **70.0** | 58.6 | 35.0 | 29.0 | **Ladprao** |
| **Growth-Led (30 / 25 / 45)** | **75.0** | 57.5 | 27.2 | 33.2 | **Ladprao** |
| **Alt: Balanced (ใช้ Within-Q Repeat)** | **83.7** | 61.2 | 19.8 | 37.3 | **Ladprao** |
| **Loyalty-Led (30 / 45 / 25)\*** | 55.0 | **67.7** | 34.8 | 34.4 | Ratchada\* |

> **ข้อสังเกตเชิงสถิติ (\*):** อัตราการซื้อซ้ำ 3 ปีของทั้ง 4 สาขาอยู่ระหว่าง `41.56%–42.10%` (ห่างกันเพียง `0.54 pp` ซึ่งแทบไม่ต่างกันในทางปฏิบัติ) เมื่อทำ Min-Max Scaling ช่องว่าง `0.54 pp` จะถูกขยายเป็น `0` กับ `100` ทำให้เฉพาะกรณีอัดน้ำหนัก Repeat สูงถึง `45%` เท่านั้นที่ Ratchada แซงได้ ดังนั้น **Central Ladprao** จึงเป็นผู้ชนะที่ชัดเจนและมั่นคงที่สุด

![Flagship Selection 3-KPI Breakdown & Sensitivity](figures/02_branch_kpi_scorecard.svg)

![Order Value Skewness & Double Day Promo Impact](figures/03_distribution_and_double_day.svg)

---

## 4. การเปรียบเทียบ Granularity & พยากรณ์ยอดขายด้วย Linear Regression

### 4.1 เหตุผลการตัดสินใจเลือก Granularity (Daily vs. Weekly vs. Monthly)

| ระดับความละเอียด | จำนวนข้อมูลทั้งหมด ($n$) | Train (`2023–24`) | Sealed Test (`2025`) | ค่าเฉลี่ย (THB) | ความผันผวน CV (SD/Mean) | Skewness | CV $R^2$ (`TimeSeriesSplit`) | Sealed Test $R^2$ (`Ridge α=1`) | สรุปการตัดสินใจ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Daily (Ladprao)** | 276 | 184 | 92 | 11,069 | **0.518** | +1.29 | -1.306 | -0.013 | ไม่เหมาะ (Noise รายวันสูงมาก) |
| **Weekly (Ladprao Only)** | 42 | 28 | 14 | 72,737 | 0.258 | -1.17 | -1.080 | +0.415 | ดีขึ้นมาก แต่ `n` เทรนยังน้อย (28) |
| **Weekly (Pooled 4-Branch)** | **166** | **110** | **56** | **63,936** | **0.284** | **-0.80** | **+0.215** | **+0.620** *(Ladprao: +0.494)* | **เหมาะสมที่สุด (แนะนำ)** |
| **Monthly (Ladprao)** | 9 | 6 | 3 | 339,440 | 0.058 | +0.71 | ทำ CV ไม่ได้ | ไม่เสถียร (`n=3`) | ข้อมูลน้อยเกินไป |
| **Monthly (Pooled 4-Branch)** | 36 | 24 | 12 | 294,816 | 0.129 | -0.12 | -2.470 | +0.743 | CV ไม่เสถียร & หยาบเกินวางแผน |

![Granularity Comparison Daily vs Weekly vs Monthly](figures/04_granularity_comparison.svg)

### 4.2 Feature Correlation (Train 2023–2024 Only) & ผลการประเมินโมเดลบน Sealed Test Set ปี 2025

ก่อนเทรนโมเดลใน Notebook 02 ได้ตรวจสอบความสัมพันธ์ของตัวแปรต้นที่รู้ล่วงหน้า (`X`) กับ `Weekly Net Sales` **บนข้อมูล Train ปี 2023–2024 เท่านั้น** (ไม่แตะ Test 2025 เพื่อป้องกัน Data Leakage) พบว่า:
- ตัวแปรที่มีแรงขับเคลื่อนสูงสุดคือ **`n_days` (`r = +0.71`)** ตามด้วย **`area_Ladprao` (`+0.23`)**, **`has_dd` (`+0.13`)**, **`year_num` (`+0.12`)**, **`area_Siam` (`+0.09`)**, **`week_in_q` (`+0.02`)**, และ **`area_Ratchada` (`-0.08`)** (เทียบ Reference = `Silom`)
- ความสัมพันธ์ระหว่างตัวแปรต้นด้วยกันเองต่ำมาก (`|r| ≤ 0.34`) สอดคล้องกับค่า `VIF ≤ 1.52` *(โทนสี `RdBu`: ฟ้าเข้ม = สัมพันธ์เชิงบวกสูง, ขาว = ไม่สัมพันธ์, แดง = สัมพันธ์เชิงลบ)*

![Weekly Forecasting Features Correlation Train Only](figures/04b_weekly_feature_corr.svg)

ทุกโมเดลใช้ `Pipeline(StandardScaler + Model)` และใช้เฉพาะ **Past-only / Calendar Features ที่รู้ล่วงหน้า** (`year_num`, `week_in_q`, `n_days`, `has_dd`, `area_Siam`, `area_Ratchada`, `area_Ladprao` โดยมี Silom เป็น Reference) — **ไม่ใช้ `Volume` หรือ `Sales Revenue` งวดเดียวกันเพื่อป้องกัน Target Leakage**

```python
# ตัวอย่างโค้ดแบ่ง Train/Test ตามเวลาจริง + Pipeline ป้องกัน Data Leakage (Notebook 02)
tscv = TimeSeriesSplit(n_splits=5)
pipe = Pipeline([
    ("scaler", StandardScaler()),
    ("model", Ridge(alpha=1.0)),  # เปรียบเทียบ OLS, Ridge(1,10,50), Lasso(100,500), log1p(y)
])
pipe.fit(X_tr, y_tr)              # เทรนเฉพาะปี 2023–2024 แล้วทดสอบครั้งเดียวบน Sealed Test ปี 2025
yp_te = pipe.predict(X_te)
```

| โมเดล (Pooled 4-Branch Weekly) | CV RMSE (THB) | CV $R^2$ | Train $R^2$ | Sealed Test MAE (THB) | Sealed Test RMSE (THB) | Sealed Test $R^2$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline (Train Mean) | — | — | 0.000 | 13,946 | 19,043 | -0.003 |
| OLS Linear Regression | 13,405 | +0.201 | 0.632 | 8,983 | 11,731 | +0.619 |
| **Ridge ($\alpha = 1.0$) — Selected** | **13,301** | **+0.215** | **0.632** | **8,973** | **11,725** | **+0.620** |
| Ridge ($\alpha = 10.0$) | 13,180 | +0.244 | 0.624 | 9,007 | 11,794 | +0.615 |
| Lasso ($\alpha = 100.0$) | 13,307 | +0.217 | 0.632 | 8,948 | 11,745 | +0.619 |
| Lasso ($\alpha = 500.0$) | 13,009 | +0.262 | 0.622 | 8,902 | 11,948 | +0.605 |
| OLS + `log1p(y)` | 13,439 | +0.220 | 0.620 | 9,359 | 12,319 | +0.580 |

- **ผลพยากรณ์เฉพาะสาขาผู้ชนะ (Central Ladprao Q4 2025, 14 สัปดาห์):**
  - Baseline (Train Mean): `MAE = 15,116` บาท, `RMSE = 19,427` บาท, `$R^2 = -0.123$`
  - Single-Branch Weekly Ridge($\alpha=1$): `MAE = 9,893` บาท, `RMSE = 14,022` บาท, `$R^2 = +0.415$`
  - **Pooled 4-Branch Weekly Ridge($\alpha=1$):** **`MAE = 9,477` บาท (-37.3% vs. Baseline)**, **`RMSE = 13,044` บาท**, **`$R^2 = +0.494$`**

![Sealed Test 2025 Actual vs Predicted Weekly Net Sales](figures/05_forecast_actual_vs_pred.svg)

### 4.3 Model Diagnostics (Multicollinearity, Influence & Bias–Variance)

- **Multicollinearity (VIF):** ทุก Feature มี **`VIF ≤ 1.52`** (`year_num=1.01`, `week_in_q=1.04`, `n_days=1.02`, `has_dd=1.03`, `Area dummies=1.51–1.52`) — ไม่มีปัญหา Multicollinearity
- **High Leverage & Cook's Distance:** มีสัปดาห์ที่ Cook's $D > 4/n$ เพียง 5/110 สัปดาห์ โดย **`Max Cook's D = 0.0523`** (ต่ำกว่าเกณฑ์อันตราย `0.5` มาก) ยืนยันว่าไม่มี Outlier บิดเบือนเส้นถดถอย
- **Bias–Variance:** `Train R² = 0.632` เทียบ `Sealed Test R² = 0.620` (ช่องว่างเพียง `0.012`) แสดงว่าโมเดล **ไม่เกิด Overfitting**

![Model Diagnostics Standardized Coefficients VIF and Residuals](figures/06_model_diagnostics.svg)

---

## 5. ข้อจำกัดสำคัญ (Limitations & Transparency)

1. **Seasonality Confounding:** การหมุนเวียนสาขาในข้อมูล 3 ปีนี้ถูกผูกตายตัวกับไตรมาสเดิมทุกปี (Siam=Q1, Silom=Q2, Ratchada=Q3, Ladprao=Q4) จึงไม่สามารถแยกผลของ "ทำเล Ladprao" ออกจาก "เทศกาล Q4" ได้ 100% จากข้อมูลชุดนี้เพียงอย่างเดียว
2. **Irreducible Bulk-Order Noise:** แรงอธิบายหลักของโมเดลรายสัปดาห์ ($R^2 = 0.62$) มาจากจำนวนวันเปิดทำการในสัปดาห์ (`n_days`) และระดับฐานของแต่ละพื้นที่ (`Area`) ส่วนความแปรปรวนระหว่างสัปดาห์เต็ม 7 วันยังคงมี Natural Volatility ~`16.4%` จากลูกค้ารายใหญ่ (Bulk Orders 10–35 ถุง) ที่สั่งแบบไม่แน่นอน
3. **ข้อมูลปัจจัยภายนอกที่ยังไม่มี:** หากต้องการลด MAE ลงอีกในอนาคต ควรเก็บข้อมูล Foot Traffic ของห้าง, วันหยุดนักขัตฤกษ์, สภาพอากาศ และรายการสั่งซื้อล่วงหน้าของลูกค้าองค์กร (B2B Pre-orders)

---

## 6. วิธีรันซ้ำบน Google Colab (Reproducibility)

1. เปิด [01_eda_and_branch_selection.ipynb](notebooks/01_eda_and_branch_selection.ipynb) บน Google Colab (หรือคลิกปุ่ม **Open EDA in Colab** ด้านบนสุด) → กด **Runtime → Run all** โค้ดจะดึงไฟล์ `data/processed/sales_data.csv` จาก GitHub ให้อัตโนมัติเพื่อรัน Data Quality Audit, Correlation Analysis, EDA และคัดเลือกสาขาหลัก
2. เปิด [02_sales_forecasting_lr.ipynb](notebooks/02_sales_forecasting_lr.ipynb) บน Google Colab (หรือคลิกปุ่ม **Open Forecasting in Colab** ด้านบนสุด) → กด **Runtime → Run all** เพื่อรันการเทียบ Granularity, Feature Correlation, Linear Regression / Ridge / Lasso และสร้างกราฟ Diagnostics ทั้งหมด

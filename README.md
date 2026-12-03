# Database of Thailand Geodata with Province, District, Sub-district, Postal code, and Geo
An open dataset of Thailand's administrative divisions and postal codes is freely available for research, analysis, and application development.

## ภาพรวม
Thailand Geodata เป็นชุดข้อมูลเปิดที่รวบรวมข้อมูลภูมิศาสตร์ของประเทศไทยอย่างครบถ้วน ครอบคลุมข้อมูลระดับจังหวัด อำเภอ ตำบล และรหัสไปรษณีย์ ชุดข้อมูลนี้ออกแบบมาเพื่อให้ผู้ใช้งานเข้าถึงและนำไปใช้ได้ง่าย โดยมีให้เลือกทั้งในรูปแบบ CSV, JSON และ SQL เพื่อให้สะดวกต่อการนำไปใช้กับโครงการต่าง ๆ เช่น การวิจัย การพัฒนาแอปพลิเคชัน การวิเคราะห์ภูมิศาสตร์ และการให้บริการข้อมูลต่อสาธารณะ

**ข้อมูลในชุดนี้ประกอบด้วย:**

- จังหวัด: ชื่อและรหัสของทุกจังหวัดในประเทศไทย
- อำเภอและตำบล: ชื่อและรหัสของอำเภอและตำบล ทำให้สามารถใช้งานในโครงสร้างลำดับชั้นได้สะดวก
- รหัสไปรษณีย์: รหัสไปรษณีย์มาตรฐานสำหรับแต่ละตำบล

**รูปแบบข้อมูล:**

- CSV: เหมาะสำหรับการใช้งานในโปรแกรมสเปรดชีตและการวิเคราะห์ข้อมูล
- JSON: เหมาะสำหรับการใช้งานในแอปพลิเคชันเว็บและ API
- SQL: พร้อมนำเข้าในฐานข้อมูลโดยตรงสำหรับการใช้งานในระบบต่าง ๆ

Thailand Geodata ช่วยให้นักพัฒนา นักวิจัย และผู้สนใจทั่วไป สามารถนำข้อมูลไปใช้ประโยชน์ได้ในหลายมิติ ทั้งการพัฒนาแอปพลิเคชัน การทำแผนที่ภูมิภาค และการวิเคราะห์เชิงพื้นที่ของประเทศไทย

## ตัวอย่างการใช้งานและ Live Demo

### Web App
[GitHub Pages Demo](https://dhanabhon.github.io/thailand-geodata/examples/web-app/)

- สถิติแบบเรียลไทม์และการค้นหา
- เครื่องมือสำรวจจังหวัดแบบโต้ตอบ
- ค้นหารหัสไปรษณีย์ตามตำบล (ไทย/อังกฤษ) หรือค้นย้อนกลับจากรหัสไปรษณีย์
- รองรับอุปกรณ์มือถือ
- ใช้งานผ่าน GitHub Pages โดยไม่ต้องติดตั้งอะไร

### Interactive Map
[GitHub Pages Demo](https://dhanabhon.github.io/thailand-geodata/examples/web-map/)

- แผนที่ choropleth ของ 77 จังหวัด ระบายสีตามจำนวนอำเภอ
- คลิกจังหวัดเพื่อดูสถิติ รายชื่ออำเภอ และรหัสไปรษณีย์ทั้งหมดของจังหวัดนั้น
- Hover แสดง tooltip ภาษาไทย/อังกฤษ พร้อมจำนวนอำเภอ
- ขับเคลื่อนด้วย Leaflet + ขอบเขตจังหวัดจาก `apisit/thailand.json`

### Postal Code Lookup
[GitHub Pages Demo](https://dhanabhon.github.io/thailand-geodata/examples/postal-lookup/)

- เลือกจังหวัด อำเภอ และตำบล เพื่อค้นหารหัสไปรษณีย์
- รองรับตำบล/แขวงที่มีหลายรหัสไปรษณีย์ พร้อมรายละเอียดพื้นที่/หมู่บ้าน/ซอย (เช่น แขวงคลองกุ่ม `10240` / `10230`)
- คัดลอกรหัสไปรษณีย์ไปยัง clipboard ด้วยปุ่มเดียว
- รองรับอุปกรณ์มือถือ
- ใช้งานผ่าน GitHub Pages โดยไม่ต้องติดตั้งอะไร

### ตัวอย่างโค้ดแต่ละภาษา
ตัวอย่างการใช้งานใน [examples/](./examples/):
- **Python** - วิเคราะห์ข้อมูลด้วย pandas
- **JavaScript/Node.js** - สำหรับเว็บแอป และ API
- **Java** - พร้อม Maven และ JSON processing
- **Go** - ประสิทธิภาพสูงด้วย built-in JSON
- **PHP** - สำหรับเว็บไซต์และ CSV export
- **C#** - .NET 6 พร้อม async/await

## จำนวนจังหวัด อำเภอ ตำบล และรหัสไปรษณีย์ทั้งหมด
- 77 จังหวัด
- 928 อำเภอ
- 7,436 ตำบล
- 7,525 รายการรหัสไปรษณีย์ใน `sub_district_postal_codes` (รองรับ 86 ตำบล/แขวงที่มีมากกว่า 1 รหัสไปรษณีย์ตามประกาศไปรษณีย์ไทย)

## โครงสร้างไฟล์และฟิลด์ข้อมูล
ชุดข้อมูลใน Thailand Geodata ประกอบด้วยไฟล์ข้อมูลในหลายรูปแบบ ได้แก่ CSV, JSON และ SQL ซึ่งแต่ละไฟล์มีโครงสร้างที่ประกอบด้วยฟิลด์ต่าง ๆ ดังนี้:

**1. ไฟล​์ CSV**
   - ฟิลด์หลัก:
     - `PROVINCE_ID`: ไอดีแต่ละจังหวัด
     - `CODE`: รหัสจังหวัด
     - `PROVINCE_THAI` และ `PROVINCE_ENGLISH`: ชื่อจังหวัดทั้งภาษาไทยและภาษาอังกฤษ
     - `UPDATED_AT`: Timestamp เมื่อข้อมูลถูกอัปเดตล่าสุด
     - `CREATED_AT`: Timestamp เมื่อข้อมูลถูกสร้าง
  
**2. ไฟล์ JSON**
  - โครงสร้างข้อมูลในไฟล์ JSON จะเป็นแบบ hierarchical ทำให้ง่ายต่อการดึงข้อมูลในแต่ละระดับ:

```json
{
    "PROVINCE_ID": "Province unique ID",
    "CODE": "Province unique code",
    "PROVINCE_THAI": "Province name in Thai",
    "PROVINCE_ENGLISH": "Province name in English",
    "UPDATED_AT": "timestamp ข้อมูลอัปเดตล่าสุด",
    "CREATED_AT": "timestamp ข้อมูลที่สร้าง"
}
```

**3. ไฟล์ SQL**

- ไฟล์นี้ประกอบด้วยคำสั่ง SQL สำหรับการสร้างและใส่ข้อมูลลงในฐานข้อมูล:
  
  - โครงสร้างตาราง:
    - `provinces`: สำหรับเก็บข้อมูลจังหวัด
    - `districts`: สำหรับเก็บข้อมูลอำเภอ/เขต
    - `sub_districts`: สำหรับเก็บข้อมูลตำบล/แขวง พร้อมรหัสไปรษณีย์หลัก (`POSTAL_CODE`)
    - `sub_district_postal_codes`: สำหรับเก็บความสัมพันธ์แบบ 1:N ระหว่างตำบล/แขวงกับรหัสไปรษณีย์ทั้งหมด (รองรับตำบล/แขวงที่มีมากกว่า 1 รหัสไปรษณีย์ พร้อมคำอธิบายขอบเขตพื้นที่ `DETAIL_THAI` / `DETAIL_ENGLISH` และสถานะ `IS_PRIMARY`)

  - ฟิลด์สำคัญ:
    - `PROVINCE_ID`, `CODE`, `PROVINCE_THAI`, `PROVINCE_ENGLISH`, `UPDATED_AT`, `CREATED_AT`
    - `DISTRICT_ID`, `PROVINCE_ID`, `CODE`, `DISTRICT_CODE`, `DISTRICT_THAI`, `DISTRICT_ENGLISH`, `UPDATED_AT`, `CREATED_AT`
    - `SUB_DISTRICT_ID`, `DISTRICT_ID`, `CODE`, `SUB_DISTRICT_CODE`, `SUB_DISTRICT_THAI`, `SUB_DISTRICT_ENGLISH`, `LATITUDE`, `LONGITUDE`, `POSTAL_CODE`, `UPDATED_AT`, `CREATED_AT`
    - `POSTAL_CODE_ID`, `SUB_DISTRICT_ID`, `SUB_DISTRICT_CODE`, `POSTAL_CODE`, `IS_PRIMARY`, `DETAIL_THAI`, `DETAIL_ENGLISH`, `UPDATED_AT`, `CREATED_AT`
   
ข้อมูลเหล่านี้จะช่วยให้ผู้ใช้สามารถทำความเข้าใจโครงสร้างและรายละเอียดของข้อมูลในแต่ละฟอร์แมตได้อย่างง่ายดาย รวมถึงเลือกใช้งานรูปแบบที่เหมาะสมกับความต้องการของโปรเจกต์แต่ละประเภท

## ER Diagram
![ER Diagram](/er-diagram/er-diagram.png)

## แหล่งที่มาของข้อมูลรหัสไปรษณีย์ (Data Sources)

ข้อมูลรหัสไปรษณีย์และข้อยกเว้นสำหรับตำบล/แขวงที่มีหลายรหัสไปรษณีย์ (`sub_district_postal_codes`) อ้างอิงจาก:

- **บริษัท ไปรษณีย์ไทย จำกัด (Thailand Post)** — *รหัสไปรษณีย์ทั่วประเทศ จำแนกตามท้องที่* (ฝ่ายจัดระบบบริการ สถานะเดือนพฤษภาคม 2561): [PDF ทางการจากไปรษณีย์ไทย](https://file.thailandpost.com/upload/content/_5e856abf6c77a.pdf)
- **รายการตรวจสอบข้อยกเว้นตำบล/แขวงที่มีหลายรหัสไปรษณีย์**: อ้างอิงและตรวจสอบเทียบกับ [thailand-geography-data/thailand-geography-json](https://github.com/thailand-geography-data/thailand-geography-json) (`src/multi-postal-codes.json`)

## แนวทางการร่วมพัฒนา (Contribution Guidelines)

สามารถเข้ามา contribute ได้:

1. **Report Issues**: หากพบข้อผิดพลาดหรือมีข้อเสนอแนะ โปรดเปิด Issue พร้อมรายละเอียด
2. **Make Changes**: Fork repo, สร้าง branch ใหม่, ทำการอัปเดต และเปิด Pull Request (PR) มายัง branch หลัก โดยยึดตามรูปแบบข้อมูลที่มีอยู่ ณ ปัจจุบัน

> [!WARNING]
> ข้อมูลตำบลจากแต่ละแหล่งข้อมูลอาจมีจำนวนไม่เท่ากัน กรุณาตรวจสอบความถูกต้องข้อมูลก่อน หากมีข้อมูลเพิ่มเติมสามารถแจ้งได้ หรือ `fork` ไปแก้ไขได้เลย

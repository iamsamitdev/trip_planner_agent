# Workshop 4: Trip Planner Multi-Agent System ✈️🌏

โปรเจ็กต์นี้เป็นตัวอย่างการสร้างระบบ Multi-Agent โดยใช้ Model Context Protocol (MCP) ซึ่งประกอบด้วย 2 Agents หลักทำงานร่วมกัน:
1. **Researcher Agent**: รับผิดชอบการค้นหาข้อมูลท่องเที่ยว สภาพอากาศ และสถานที่น่าสนใจ
2. **Planner Agent**: รับผิดชอบการคำนวณงบประมาณ และบันทึกแผนการเดินทาง

##  🎯 เป้าหมายของโปรเจ็กต ์
- เรียนรู้การออกแบบระบบ Multi-Agent โดยใช้ MCP
- ฝึกการสื่อสารระหว่าง Agents ผ่านการเรียก Tools และ Resources
- สร้างแผนการเดินทางที่สมบูรณ์แบบโดยใช้ข้อมูลจากหลายแหล่ง

## 🛠️ เครื่องมือที่ใช้
- **Language Model**: Claude หรือ VSCode Copilot
- **Framework**: FastMCP (สำหรับสร้าง Agents และ Orchestrator)
- **ภาษาโปรแกรม**: Python
- **Web Server**: Uvicorn (สำหรับรัน Agents เป็น API)

## 📂 Project Structure

```
workshop4_trip_planner/
├── data/                   # เก็บไฟล์ข้อมูลแผนการเดินทาง (CSV)
│   └── itineraries/
├── src/
│   ├── agents/
│   │   ├── planner/        # Planner Agent (Budget & Itinerary)
│   │   │   ├── server.py
│   │   │   ├── resources/
│   │   │   └── tools/
│   │   └── researcher/     # Researcher Agent (Weather & Attractions)
│   │       ├── server.py
│   │       ├── prompts/
│   │       └── tools/
│   ├── shared/             # Config ที่ใช้ร่วมกัน
│   └── utils/              # Utility functions
├── main_server.py          # Entry point สำหรับรันรวมทุก Agent
├── pyproject.toml          # Dependencies configuration
└── README.md
```

## 🚀 วิธีการรันโปรเจ็กต์ (How to Run)

คุณสามารถเลือกวิธีรันได้ 2 แบบ ดังนี้:

### แบบที่ 1: รันแยกทีละ Agent (Recommended for Debugging)
เปิด Terminal 2 หน้าต่าง แล้วรันคำสั่งแยกกัน:

**Terminal 1 (Researcher):**
```bash
uv run src/agents/researcher/server.py
```

**Terminal 2 (Planner):**
```bash
uv run src/agents/planner/server.py
```

### แบบที่ 2: รันรวมด้วย Main Server (Recommended for Usage)
รันไฟล์เดียวเพื่อเปิดใช้งานทั้ง 2 Agents พร้อมกัน:

```bash
uv run main_server.py
```

---

## 🧪 ตัวอย่างการใช้งาน (Usage Scenarios)

### Scenario 1: วางแผนเที่ยวใหม่ (Zero to Hero) ✈️
**เป้าหมาย:** ให้ Claude / VSCode Copilot  เรียก Researcher หาข้อมูลก่อน -> แล้วส่งต่อข้อมูลนั้นให้ Planner คำนวณและบันทึก

**Copy Prompt นี้ไปสั่ง Claude:**
```text
ฉันอยากวางแผนไปเที่ยว Tokyo 5 วัน ไปกับแฟน (รวม 2 คน)
เราชอบที่เที่ยวแนว History และ Nature

ช่วยทำงานตามขั้นตอนต่อไปนี้ให้หน่อย:
1. ให้ Researcher เช็คสภาพอากาศที่ Tokyo และแนะนำที่เที่ยวตามความสนใจของเรา
2. ถ้าอากาศดูโอเค ให้ Planner ช่วยคำนวณงบประมาณ (สมมติว่าใช้เงินวันละ 6,000 บาทต่อคน)
3. สรุปแผนการเดินทางคร่าวๆ แล้วสั่ง Planner ให้บันทึกข้อมูลทั้งหมดลงไฟล์ชื่อ "trip_tokyo.csv" ให้ด้วย
```

**สิ่งที่ควรเกิดขึ้น (Claude's / VSCode Copilot Process):**
1. เรียก `researcher.get_weather_forecast("Tokyo")`
2. เรียก `researcher.search_attractions("Tokyo", "history")` และ `"nature"`
3. นำข้อมูลมาประมวลผลเป็นแผน
4. เรียก `planner.calculate_budget` (5 วัน, 6000 บาท, 2 คน)
5. เรียก `planner.save_itinerary` เพื่อบันทึกลงไฟล์

---

### Scenario 2: รื้อฟื้นความจำและแก้ไขแผนเดิม (Context & Memory) 📂
**เป้าหมาย:** ทดสอบการอ่านไฟล์ (Resource) จาก Planner แล้วใช้ Researcher หาข้อมูลเพิ่ม เพื่อมาอัปเดตแผน

**Copy Prompt นี้ไปสั่ง Claude / VSCode Copilot:**
```text
ช่วยเช็ค Resource แผนเที่ยวของ bangkok ที่ฉันเคยบันทึกไว้ให้หน่อย (itinerary://bangkok)
ฉันอยากรู้ว่าในแผนเดิมมีกิจกรรมอะไรบ้าง?

และช่วยให้ Researcher หาที่เที่ยวแนว "Shopping" ใน Bangkok มาเพิ่มให้หน่อย
จากนั้นช่วยอัปเดตไฟล์แผนเดินทาง โดยเพิ่มที่เที่ยวใหม่เข้าไป และปรับงบประมาณเพิ่มอีก 5,000 บาท
```

**สิ่งที่ควรเกิดขึ้น:**
1. Claude / VSCode Copilot จะอ่าน Resource `itinerary://bangkok` (ดึงข้อมูลจากไฟล์ `trip_bangkok.csv`)
2. เรียก `researcher.search_attractions("bangkok", "shopping")`
3. นำข้อมูลเก่าและใหม่มารวมกัน
4. เรียก `planner.save_itinerary` เพื่อบันทึกทับหรืออัปเดตไฟล์เดิม

---

### Scenario 3: ลองของยาก (Chain of Thought) ⚡
**เป้าหมาย:** สั่งงานแบบกำกวม เพื่อดูว่า Orchestrator ฉลาดพอที่จะเรียก Agent หลายรอบไหม

**Copy Prompt นี้ไปสั่ง Claude / VSCode Copilot:**
```text
ช่วยเปรียบเทียบงบประมาณระหว่างไปเที่ยว London 4 วัน กับ Tokyo 4 วัน ให้หน่อย (งบวันละ 5,000 บาท/คน ไปคนเดียว)
และเช็คสภาพอากาศของทั้งสองเมืองให้ด้วย อันไหนน่าไปกว่ากันในช่วงนี้?
```

**สิ่งที่ควรเกิดขึ้น:**
1. เรียก `researcher.get_weather_forecast` (2 ครั้ง: Tokyo และ London)
2. เรียก `planner.calculate_budget` (2 ครั้ง: Tokyo และ London)
3. Claude / VSCode Copilot จะนำข้อมูลทั้งหมดมาเปรียบเทียบและสรุปให้คุณฟัง

---

## 💡 วิธีสังเกตผลลัพธ์
ขณะที่ Claude / VSCode Copilot กำลังทำงาน ให้สังเกตที่ **ไอคอนปลั๊กไฟ (หรือ Tool Indicator)** ครับ คุณจะเห็นมันเด้งสลับไปมาระหว่าง:

🔨 `Using Researcher Agent...`
🔨 `Using Planner Agent...`

ถ้าเห็นแบบนี้แสดงว่าระบบ Multi-Agent ของคุณสมบูรณ์แบบแล้วครับ! ลองทดสอบดูได้เลยครับ

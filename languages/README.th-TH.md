# ตัวอย่างปลั๊กอิน StablEdge

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <b>ไทย</b> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge) ตัวอย่างสาธารณะและเทมเพลตเริ่มต้นของปลั๊กอิน พร้อม Skill (plugin-creator) ที่ใช้เขียนปลั๊กอินใน StablEdge ปรับแก้หรือนำไปทำปลั๊กอินของตัวเองได้ สัญญาอนุญาตคือ Apache-2.0

## มีอะไรบ้าง

| โฟลเดอร์ | เนื้อหา |
|---|---|
| `skills/plugin-creator/` | Skill สำหรับสร้างปลั๊กอิน: `SKILL.md` และคู่มืออีก 14 เล่ม อธิบาย manifest หน้าต่าง Worker ที่จัดเก็บ เครือข่าย การทำงานร่วมกับ Agent การแพ็ก และการแก้ปัญหา |
| `templates/` | เทมเพลตเริ่มต้นสามแบบ: แผงเวิร์กสเปซ หน้าต่างแยก เบื้องหลัง Worker |
| `examples/` | ตัวอย่างเล็กแปดอย่าง แต่ละอย่างสาธิตเพียงหนึ่งหรือสองความสามารถ |
| `plugins/` | ปลั๊กอินทางการแบบสมบูรณ์สามตัว |
| `sdk/` | ประเภทอินเทอร์เฟซ (TypeScript) ของ API ที่หน้าปลั๊กอินและ Worker เรียกได้ |
| `protocol/` | schema ของ manifest และทะเบียนโปรโตคอล ปลั๊กอินใหม่เขียนตาม `protocol/v3/manifest.schema.json` |

**ตัวอย่าง**

| ตัวอย่าง | สิ่งที่สาธิต |
|---|---|
| `workspace-example` | แผงเวิร์กสเปซที่เล็กที่สุด พร้อม Skill ที่ให้ Agent อ่านและแก้ไขแผงได้ |
| `idea-board` | บันทึกไอเดีย: แผงเวิร์กสเปซ + Agent Skill |
| `task-board` | กระดานงาน: แผงเวิร์กสเปซ + Agent Skill |
| `worker-ocr` | ปลั๊กอินมี Worker ของตัวเองเรียกบริการ OCR เมื่อไม่มีบริการจะใช้ตัวสำรองแบบง่ายในปลั๊กอิน |
| `global-ocr-worker` | บริการ Worker ส่วนกลาง (Python) ที่หลายปลั๊กอินใช้ร่วมกัน |
| `window-demo` | หน้าต่างปลั๊กอิน หน้าต่างลอย หน้าแรกสุด แถบข้อมูล และการประกาศตัวแก้ไข |
| `float-agent-demo` | เรียก Agent จากหน้าต่างลอย รับอีเวนต์แบบสตรีม ดูยอดเงินและการใช้งาน |
| `starter-cards-demo` | การ์ดตัวอย่างในหน้าบทสนทนาใหม่และชิปบทสนทนา |

**ปลั๊กอินแบบสมบูรณ์**

| ปลั๊กอิน | คืออะไร |
|---|---|
| `perf-monitor` | วิดเจ็ตแถบด้านบน แสดงการใช้งาน CPU หน่วยความจำ และ GPU ของเครื่องแบบเรียลไทม์ |
| `obsidian-notes` | คลังโน้ต Markdown ในเครื่อง มี Worker และ Agent อ่านเขียนโน้ตได้ |
| `desk-pet` | เพื่อนร่วมโต๊ะ: ตัวละครในหน้าต่างลอย กะพริบตา งีบหลับ และช่วยถาม Agent แทนคุณได้ |

## วิธีใช้งาน

- **ให้ Agent เขียน**: StablEdge มี plugin-creator อยู่ในตัวแล้ว แค่บอกในบทสนทนาว่าอยากได้ปลั๊กอินอะไร เมื่อ Agent เขียนเสร็จจะใช้ `plugin_pack` แพ็กเป็นไฟล์ `.seplugin` ดับเบิลคลิกตัวติดตั้ง แล้วกด "ติดตั้งและเปิดใช้งาน" ในหน้ายืนยัน
- **แก้ตามตัวอย่าง**: ส่งโฟลเดอร์ตัวอย่างให้ Agent แก้ไขให้เสร็จแล้วแพ็กด้วย `plugin_pack` `plugin_pack` จะคำนวณแฮชใหม่ตามไฟล์จริงและลงนามด้วยลายเซ็นผู้สร้างในเครื่องคุณ ตัวอย่างบางตัวยังมี `publisher_key_id` และ `signature` เก่าค้างอยู่ใน manifest จะถูกเขียนทับตอนแพ็ก เขียนปลั๊กอินใหม่ไม่ต้องใส่สองรายการนี้
- **อ่าน Skill เดี่ยว ๆ**: `skills/plugin-creator/` เป็นชุดเดียวกับที่ StablEdge มีในตัว เส้นทาง `plugin/sdk/…` และ `plugin/protocol/…` ในคู่มือตรงกับ `sdk/` และ `protocol/` ที่รากรีโปนี้ เอกสารใน `docs/` อยู่ใน [รีโปหลัก StablEdge](https://github.com/StablEdge/StablEdge)
- **ทดสอบ**: `plugins/*/tests/` เขียนด้วย vitest และ jsdom

เนื้อหาในรีโปนี้มาจากซอร์สโค้ดของ StablEdge Me 0.4.6 และอัปเดตตาม StablEdge เวอร์ชันใหม่

## สัญญาอนุญาต

[Apache-2.0](../LICENSE) ไฟล์เหล่านี้ในรีโปหลัก StablEdge ใช้สัญญาอนุญาต FSL-1.1-ALv2 ส่วนชุดในรีโปนี้ใช้ Apache-2.0 ไฟล์ของบุคคลที่สามใช้สัญญาอนุญาตของแต่ละฝ่าย ดูรายการได้ที่ [NOTICE](../NOTICE)

"StablEdge" "StablEdge Me" "稳定岛" และโลโก้ StablEdge เป็นเครื่องหมายการค้า ไม่อยู่ในขอบเขตสัญญาอนุญาต Apache-2.0 ปลั๊กอินของคุณเขียนว่า "สำหรับ StablEdge" ได้ แต่อย่าเรียกว่าเป็นปลั๊กอินทางการ

## การมีส่วนร่วม

ยินดีต้อนรับ Issue และ Pull Request และยินดีให้แชร์ปลั๊กอินที่คุณทำ การมีส่วนร่วมที่ส่งมาอยู่ภายใต้ Apache-2.0

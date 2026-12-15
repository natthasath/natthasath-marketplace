# 🎉 natthasath-marketplace

A Claude Code plugin marketplace bundling 19 plugins, 70 skills, and 2 agents across PKM, project planning, session management, content writing, language, design, productivity, legal/regulatory research, and Claude Code mods — install with a single command and start using slash commands right away.

![plugins](https://img.shields.io/badge/plugins-19-blue)
![skills](https://img.shields.io/badge/skills-70-brightgreen)
![agents](https://img.shields.io/badge/agents-2-orange)
![Claude Code](https://img.shields.io/badge/Claude_Code-marketplace-8A63D2)
![license](https://img.shields.io/github/license/natthasath/natthasath-marketplace)

![banner](./images/banner.svg)

### ✨ Plugins

| Plugin | Skills | วัตถุประสงค์ |
|---|---|---|
| [`compliance`](plugins/compliance/README.md) | 2 agents | ค้นและสรุปกฎหมาย ระเบียบ ข้อบังคับจากแหล่งทางการ — Regulation Researcher (กฎหมายทั่วไป) และ Procurement Advisor (ระเบียบจัดซื้อจัดจ้างภาครัฐ) |
| [`capacities`](plugins/capacities/README.md) | 7 | จัดการ PKM บน Capacities — Tags, Knowledge Notes และ Text Formatting |
| [`creative`](plugins/creative/README.md) | 3 | แนะนำแนวทางออกแบบ — Design Style, Font Pairing, Web Design และ Note-taking |
| [`document`](plugins/document/README.md) | 2 | จัดการเอกสารภาษาไทย — ตรวจสอบหนังสือราชการ และ blind ข้อมูล sensitive |
| [`drive`](plugins/drive/README.md) | 1 | บันทึกไฟล์ไปยัง Google Drive อัตโนมัติ — ค้นหาและดาวน์โหลด ebook/PDF ผ่าน Google Apps Script |
| [`github`](plugins/github/README.md) | 2 | จัดการงาน GitHub repo — เลือก/ติดตั้ง License และแนะนำ Tag สำหรับเก็บ repo ลง Capacities |
| [`insight`](plugins/insight/README.md) | 2 | วิเคราะห์ web analytics — Google Analytics 4 และ Microsoft Clarity ผ่าน MCP |
| [`language`](plugins/language/README.md) | 2 | จัดการงานด้านภาษา — ล่ามแปลต่อเนื่อง และ English Mentor |
| [`masterplan`](plugins/masterplan/README.md) | 5 | วางแผนโปรเจกต์ซอฟต์แวร์ — Requirement, Architecture และ Database Design |
| [`obsidian`](plugins/obsidian/README.md) | 1 | คลังความรู้แบบ markdown ที่เก็บนอก repo — เริ่มจาก Cookbook เทคนิคการใช้งาน AI CLI/Tools (Claude Code CLI, Claude Design, Codex CLI, Antigravity CLI) |
| [`productive`](plugins/productive/README.md) | 20 | เพิ่มประสิทธิภาพการทำงาน — สรุปประชุม, ดาวน์โหลด PDF, ประเมินงาน IT, สร้าง Flashcard, สัมภาษณ์แบบ Socratic stress-test, ดัดแปลง skill จากที่อื่น, เข้ารหัสไฟล์สำหรับส่งต่ออย่างปลอดภัย, วิเคราะห์ Single Point of Failure, วางแผนรับมือสถานการณ์หน้างาน, บันทึก event ลง Google Calendar, ดูแลลิสต์หนังสือ (อยากได้/ซื้อแล้ว) จาก SE-ED/Naiin, ร่าง/rewrite ข้อความประชาสัมพันธ์ตามระดับความเป็นทางการและเจตนา, ชวนคิดวิเคราะห์แบบโสเครตีสด้วยการถามคำถามนำทาง และเขียนคู่มือติดตั้ง/ตั้งค่าแบบสั้นกระชับสไตล์ quick-reference |
| [`projects`](plugins/projects/README.md) | 15 | จัดการ development project — scaffold workflow ตั้งแต่ setup จนถึง ship |
| [`refactor`](plugins/refactor/README.md) | 5 | ปรับปรุงโครงสร้างไฟล์ — Docker, Shell Script, README (พร้อม banner image อัตโนมัติ และ screenshots สูงสุด 3 รูป) และโครงสร้าง command ของ CLI tool |
| [`roleplay`](plugins/roleplay/README.md) | 4 | จำลองบทบาทเพื่อฝึกทักษะ — สัมภาษณ์งาน, สอบสวน, กลยุทธ์ และภาษาอังกฤษ |
| [`session`](plugins/session/README.md) | 2 | จัดการ Session ของ Claude Code — ตั้งชื่อ บันทึกจุดประสงค์ และเขียนเอกสารส่งไม้ต่อตอนจบ session |
| [`social`](plugins/social/README.md) | 2 | สร้างโพสต์โซเชียลมีเดีย — Facebook และ LinkedIn |
| [`utility`](plugins/utility/README.md) | 2 | จัดการระบบปฏิบัติการ — OS Setup และ Config Snapshot |

### 🧩 Mods

ปรับแต่งหน้าตา/พฤติกรรมของ Claude Code เอง ผ่าน hooks (ไม่ใช่ domain skill) — bundle อยู่ใน marketplace นี้ที่ `/mods` แยกจาก `/plugins`

| Mod | วัตถุประสงค์ |
|---|---|
| [`mods-gitgraph`](mods/mods-gitgraph/README.md) | แสดง git commit graph แบบมีสีในแถบด้านข้าง เหมือน SourceTree/GitKraken — branch/tag pills, right-click menu, push/fetch, multi-repo, search, settings |
| [`mods-filetree`](mods/mods-filetree/README.md) | file tree แบบ IDE ในแถบด้านข้าง fork ของ data-goblin/claude-code-filetree (MIT) — git, size/loc/date, ค้นหาชื่อ/เนื้อหา, Claude activity shimmer, guards, preview, treemap, diff |
| [`mods-matrixcode`](mods/mods-matrixcode/README.md) | แสดง Matrix-style digital rain สีเขียว neon ในแถบด้านข้าง — ไหลเฉพาะตอน Claude ทำงาน ยิ่งทำงานหนักยิ่งไหลเยอะ/เร็วขึ้น |

### 🧩 Community Plugins

Plugin จากนักพัฒนาอื่นที่แนะนำ — ไม่ได้ bundle อยู่ใน marketplace นี้ ต้องติดตั้งแยกจาก repo ต้นทางเอง

| Plugin | Author | วัตถุประสงค์ |
|---|---|---|
| [`diagram-design`](https://github.com/cathrynlavery/diagram-design) | Cathryn Lavery | สร้างไดอะแกรมสไตล์ editorial 38 แบบ (architecture, flowchart, ER, Gantt, Sankey ฯลฯ) ส่งออกเป็นไฟล์ standalone HTML/SVG/PNG |

### 🧩 Community Mods

Mod ที่ปรับแต่งหน้าตา/พฤติกรรมของ Claude Code เอง (ไม่ใช่ domain skill) — ต้องติดตั้งแยกจาก repo ต้นทาง

| Mod | Author | Page | วัตถุประสงค์ |
|---|---|---|---|
| [`claude-code-filetree`](https://github.com/data-goblin/claude-code-filetree) | data-goblin | — | Sidebar แสดง file tree แบบ live ว่า Claude กำลังอ่าน/เขียนไฟล์ไหน พร้อม git status, diff และ preview |
| [`claude-code-mods`](https://github.com/hamzafer/claude-code-mods) | hamzafer | [claude-mods.com](https://claude-mods.com/context-bar/) | ชุด plugin แสดงสถานะการทำงานแบบ real-time พร้อม safety guard และมินิเกมเสริม |
| [`claude-skins`](https://github.com/hellosverre/claude-skins) | hellosverre | [claude-mods.com](https://claude-mods.com/claude-skins/) | เปลี่ยนหน้าตา output เป็น card สำหรับ diff/table/Mermaid พร้อม 15 ธีม สลับได้ด้วย `/skin` |
| [`agent-standup`](https://github.com/Atoll92/agent-standup) | Atoll92 | [claude-mods.com](https://claude-mods.com/agent-standup-band/) | จำลอง stand-up แบบ live แสดงสถานะ agent/sub-agent ที่กำลังทำงาน ติดขัด หรือรออะไรอยู่ |
| [`claude-mods`](https://github.com/augiefra/claude-mods) | augiefra | [claude-mods.com](https://claude-mods.com/token-weather-usage/) | Status band เหนือ prompt แสดง context, usage limit, cache timing, cost และ agent ที่กำลังรัน |
| [`claude-carbon`](https://github.com/gwittebolle/claude-carbon) | gwittebolle | [claude-mods.com](https://claude-mods.com/claude-carbon/) | ประเมิน carbon footprint ของ session จาก token usage พร้อมบันทึกประวัติลง SQLite local |
| [`moo.md`](https://github.com/saadshahd/moo.md) | saadshahd | [claude-mods.com](https://claude-mods.com/moo-hope/) | ชุด skill คุมการตัดสินใจ (intent/shape/freeze/router) ให้ผู้ใช้กำกับทิศทางก่อนโค้ดถูกเขียน |
| [`claude-flightdeck`](https://github.com/scasella/claude-flightdeck) | scasella | [claude-mods.com](https://claude-mods.com/claude-flightdeck/) | Dashboard แสดง context usage, cost, permission check และ subagent activity แบบ read-only เท่านั้น |
| [`ribbon`](https://github.com/robonuggets/ribbon) | robonuggets | [claude-mods.com](https://claude-mods.com/robonuggets-ribbon/) | Status band แบบเรียบง่าย แสดง usage limit (7 วัน/5 ชั่วโมง) และสถานะ prompt cache |

### 🚀 Install

```shell
# 1. เพิ่ม marketplace
/plugin marketplace add natthasath/natthasath-marketplace

# 2. ติดตั้ง plugin ที่ต้องการ
/plugin install compliance@natthasath-marketplace
/plugin install capacities@natthasath-marketplace
/plugin install creative@natthasath-marketplace
/plugin install document@natthasath-marketplace
/plugin install drive@natthasath-marketplace
/plugin install github@natthasath-marketplace
/plugin install insight@natthasath-marketplace
/plugin install language@natthasath-marketplace
/plugin install masterplan@natthasath-marketplace
/plugin install mods-gitgraph@natthasath-marketplace
/plugin install mods-filetree@natthasath-marketplace
/plugin install mods-matrixcode@natthasath-marketplace
/plugin install obsidian@natthasath-marketplace
/plugin install productive@natthasath-marketplace
/plugin install projects@natthasath-marketplace
/plugin install refactor@natthasath-marketplace
/plugin install roleplay@natthasath-marketplace
/plugin install session@natthasath-marketplace
/plugin install social@natthasath-marketplace
/plugin install utility@natthasath-marketplace
```

### 📜 License

This project is licensed under the [MIT License](LICENSE).

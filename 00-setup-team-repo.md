# แบบฝึกหัด 00 — สร้าง repository สำหรับทีมของคุณ

> **ทำสิ่งนี้เพียงครั้งเดียว ร่วมกันเป็นทีม ก่อนที่จะทำสิ่งอื่นๆ ในชุดที่ 2** คุณจะสร้าง GitHub repository ที่แชร์กัน 1 แห่ง เพื่อให้ทุกคนในทีมร่วมกันใช้งานไปตลอดทั้งวัน ทุกอย่างในแบบฝึกหัด 01–04 จะเกิดขึ้นภายใน repo นี้

## ใครทำหน้าที่อะไร

เลือก **หนึ่งคน** เพื่อทำหน้าที่เป็น **เจ้าของ repo (repo owner)** สำหรับการตั้งค่า (คุณสามารถหมุนเวียนหน้าที่อื่นๆ ได้ในภายหลัง) เจ้าของทำการสร้าง repo ส่วนคนอื่นๆ ทั้งหมดจะเข้าร่วมในฐานะผู้ร่วมงาน (collaborator)

## ส่วน A — เจ้าของ: สร้างและใส่ข้อมูลตั้งต้นใน repo

1. **สร้าง repo เปล่าบน GitHub** ตั้งชื่อคล้ายๆ `team-<ชื่อทีมของคุณ>-practice` **ห้าม** เพิ่ม README/.gitignore/license — คุณจะต้อง push ไฟล์เริ่มต้นของคุณเอง คัดลอก SSH หรือ HTTPS URL ของ repo มา

2. **หยิบไฟล์เริ่มต้น (starter files)** ชุดนี้มีจุดเริ่มต้นที่ทำมาให้พร้อมใช้งานแล้วในโฟลเดอร์ `starter/` (ดู `starter/README.md`) คุณจะต้องคัดลอกไฟล์ `package.json` **และ** โฟลเดอร์ `team/` ของมันไปไว้ใน repo ใหม่ของคุณ (ไฟล์ `package.json` กำหนด `"type": "module"` เพื่อให้ Node รันโค้ด `import`/`export` ได้)

3. **สร้าง repo ในเครื่องของคุณ (locally), เพิ่มไฟล์เริ่มต้น และ push:**
   ```bash
   mkdir team-<yourteam>-practice
   cd team-<yourteam>-practice
   git init
   git branch -M main

   # คัดลอกไฟล์ package.json และโฟลเดอร์ team/ จาก starter มาไว้ใน repo ใหม่นี้
   cp /path/to/this-kit/starter/package.json ./package.json
   cp -r /path/to/this-kit/starter/team ./team

   git add .
   git commit -m "Seed team practice repo"
   git remote add origin <your-repo-url>
   git push -u origin main
   ```

4. **ยืนยันว่าการทดสอบสามารถทำงานได้ (Confirm the tests run)** บน repo ที่เพิ่งสร้างใหม่:
   ```bash
   node team/roster.test.js   # -> All tests passed ✅
   node team/config.test.js   # -> All tests passed ✅
   node team/utils.test.js    # -> All tests passed ✅
   ```

5. **เพิ่มเพื่อนร่วมทีมของคุณเป็นผู้ร่วมงาน (collaborators)** ไปที่ GitHub → repo ของคุณ → **Settings → Collaborators** → เพิ่มเพื่อนร่วมทีมแต่ละคน พวกเขาจะต้องกดยอมรับคำเชิญทางอีเมล

6. **ปกป้อง branch `main` (Protect `main`)** ไปที่ GitHub → **Settings → Branches → Add branch ruleset** (หรือ "Add rule"): กำหนดเป้าหมาย (target) ไปที่ `main` และกำหนดให้ต้องมี **pull request และมีการอนุมัติ (approval) อย่างน้อย 1 ครั้ง** ก่อนที่จะทำการ merge ได้ สิ่งนี้จะทำให้ระเบียบวินัยของ GitHub Flow เกิดขึ้นจริง: จะไม่มีใครสามารถ push ตรงเข้าสู่ `main` ได้

## ส่วน B — คนอื่นๆ ทั้งหมด: โคลน (clone) repo

เมื่อคุณกดยอมรับคำเชิญการเป็นผู้ร่วมงาน (collaborator invite) เรียบร้อยแล้ว:

```bash
git clone <your-repo-url>
cd team-<yourteam>-practice
node team/roster.test.js   # -> All tests passed ✅
```

## ตรวจสอบด้วยตัวเอง (ในฐานะทีม)

- [ ] repo มีอยู่จริงบน GitHub และเพื่อนร่วมทีมทุกคนสามารถมองเห็นได้
- [ ] ไฟล์ `package.json` และโฟลเดอร์ `team/` จาก `starter/` อยู่บน branch `main` แล้ว และไฟล์ทดสอบทั้งสามไฟล์ผ่านทั้งหมด
- [ ] `main` ได้รับการปกป้อง: การ push โดยตรงจะถูกปฏิเสธ และจำเป็นต้องทำ PR + อนุมัติ 1 ครั้ง
- [ ] เพื่อนร่วมทีมทุกคนได้โคลน repo ลงเครื่องของตนเอง (locally) แล้ว

> **ยังไม่มี GitHub ใช่ไหม?** คุณสามารถทำชุดที่ 2 ทั้งหมดได้โดยใช้แค่ Git ในเครื่องเท่านั้น (local Git only) — ให้สอบถามผู้สอนของคุณสำหรับการตั้งค่าแบบ local-only (มีอยู่ในคู่มือผู้สอน)

➡️ ต่อไป: `01-github-flow.md` ที่แต่ละคนจะได้เริ่มการมีส่วนร่วมจริงๆ ครั้งแรกกับ repo นี้

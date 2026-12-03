# XTM Bench

**เปิดใช้งาน / Open:** https://saetiew.github.io/xtm-simulator/ · ภาษาไทย / English (ปุ่ม ไทย | EN มุมขวาบน · หรือ `?lang=en`)

## ภาษาไทย

เว็บจำลองการถ่ายภาพรังสีเอกซ์แบบสามมิติ (X-ray tomographic microscopy) แบบโต้ตอบได้

ลำดับในระบบ: รังสีเอกซ์ → ตัวอย่างบนแท่นหมุน → ฉากเรืองแสง (scintillator) → กระจก 45° → เลนส์วัตถุ → กล้อง

- เปลี่ยนเลนส์วัตถุ 1× / 2× / 4× / 5× / 10× / 20× / 40× พลังงานรังสีเอกซ์ ความหนาฉากเรืองแสง (2–100 µm) กล้อง และระยะตัวอย่าง–ฉาก (phase contrast)
- ดูภาพที่กล้องเห็น: ภาพดิบ, flat field, หลังปรับแก้, −ln(I/I₀)
- ตัวเลขออกแบบพร้อมสถานะ: ขนาดพิกเซลจริง, พื้นที่ภาพ, ความละเอียด, DOF, รังสีทะลุ, สัญญาณต่อพิกเซล, จำนวนมุมที่ควรใช้, เวลาสแกน
- ส่วนเปลี่ยนเลนส์: แผนผังระยะ WD / parfocal, ภาพขยายสำหรับโฟกัส, ออโต้โฟกัส และรายการสิ่งที่ต้องปรับหลังเปลี่ยนเลนส์
- จำลองการสแกน: ซิโนแกรม และภาพตัดขวางจาก filtered back projection เทียบกับภาพเฉลย
- ลองทำให้ภาพเพี้ยน: แกนหมุนเยื้อง, วงแหวนจากพิกเซลเสีย, ไม่ปรับแก้ flat field, มุมน้อยเกินไป
- ภารกิจฝึกปรับเครื่อง 3 ข้อ

ภาพจำลองเพื่อการเรียนรู้ ตัวเลขทั้งหมดเป็นค่าประมาณหรือค่าสมมติ ไม่ใช่สเปกจริงของเครื่องหรือบีมไลน์ใด (2× และ 5× ใช้ NA ตามเลนส์จริง OB6110 / OB6120 ส่วนเลนส์อื่นเป็นค่าสมมติ)

## English

An interactive simulator of X-ray tomographic microscopy.

Optical chain: X-rays → sample on a rotation stage → scintillator → 45° mirror → objective → camera

- Change the objective (1× / 2× / 4× / 5× / 10× / 20× / 40×), X-ray energy, scintillator thickness (2–100 µm), camera and sample–scintillator distance (phase contrast)
- See what the camera sees: raw, flat field, corrected, −ln(I/I₀)
- Design numbers with status badges: effective pixel, field of view, resolution, DOF, transmission, signal per pixel, recommended number of angles, scan time
- Objective change: WD / parfocal diagram, 1:1 focus view, autofocus, and a checklist of what to readjust after a switch
- Scan simulation: sinogram and filtered back projection slice compared with the true slice
- Break it on purpose: off-centre rotation axis, ring artefacts, no flat-field correction, too few angles
- Three tuning missions

For learning only. All numbers are estimates or assumed values, not the specification of a real instrument or beamline (2× and 5× use the NA of the real OB6110 / OB6120 objectives; the other objectives are hypothetical).

Single file (`index.html`), no install — open it in a browser.

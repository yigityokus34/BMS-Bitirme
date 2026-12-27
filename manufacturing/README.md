# 🏭 Üretim ve Dizgi Paketi (Rev 3.23 — Fab & PCBA)

Bu klasör, **BMS 8S1P Rev 3.23** kartının PCB imalatı (Fab) ve bileşen dizgisi (PCBA) için gereken tüm doğrulanmış üretim dosyalarını disiplinlere göre ayrılmış halde içerir.

📄 **Önce Okuyun:** [`FAB_AND_ASSEMBLY_NOTES_REV3_23.txt`](FAB_AND_ASSEMBLY_NOTES_REV3_23.txt) (PCB üreticisine ve dizgi firmasına doğrudan iletilecek resmi TR/EN teknik şartname).

---

## 1️⃣ PCB Üreticisine (Fab) Verilecekler — [`gerbers/`](gerbers/)

- **Hazır ZIP paketi:** [`gerbers/BMS_8S1P_Avionics_Rev3_23_GERBER_DRILL.zip`](gerbers/BMS_8S1P_Avionics_Rev3_23_GERBER_DRILL.zip)
- **Açık katman dosyaları:** [`gerbers/layers/`](gerbers/layers/) (18 adet RS-274X Gerber + metrik Excellon delik dosyası)

| Uzantı | Katman / Görev |
|---|---|
| `.GTL` / `.GBL` | L1 Üst Bakır (`2 oz`) / L4 Alt Bakır (`2 oz`) |
| `.G1` / `.G2` | L2 İç Bakır (`1 oz`) / L3 İç Bakır (`1 oz`) |
| `.GTS` / `.GBS` | Üst / Alt Lehim Maskesi (Yeşil LPI — güç barası pencereleri kasıtlı olarak açıktır) |
| `.GTP` / `.GBP` | Üst / Alt Lehim Pastası (Stencil) |
| `.GTO` / `.GBO` | Üst / Alt Beyaz Serigrafi (Silkscreen) |
| `.GM1` / `.GKO` | Kart dış konturu (`160 × 110 mm`) + **2 × 2,0 mm CAN yalıtım yarıkları** / Keep-out |
| `-Plated.TXT` / `-NonPlated.TXT` | Metrik Excellon delik dosyaları (`1.174 PTH + 6 NPTH = 1.180 delik`) |
| `.DRR` / `.LDP` / `.REP` / `.EXTREP` | Delik raporu, katman eşleşmesi ve açıklık (aperture) raporları |

### Zorunlu Üretici Şartları (Teklifte Yazılı Onaylanmalı)
- **Boyut & Kalınlık:** `160 × 110 mm`, toplam `1,60 mm ±10%`, **4 katman simetrik FR-4 (`Tg ≥ 170 °C`)**.
- **Bakır Kalınlığı:** Dış katmanlar **2 oz (`70 µm`) bitmiş**, iç katmanlar **1 oz (`35 µm`)**, delik içi kaplama ortalama `≥ 25 µm`.
- **Yüzey Kaplama:** **ENIG** önerilir (0,5 mm aralıklı LQFP-100 / TQFP-48 için düz pad); kurşunsuz HASL kabul edilebilir.
- **Maske Açıklıkları:** Güç bakırı üzerindeki açık pencerelere fabrika tarafından ekstra lehim kaplaması **yapılmamalıdır**; yalnızca yüzey kaplaması uygulanır.
- **CAN Yarıkları & Test:** `.GM1` üzerindeki 2 × 2,0 mm frezelenmiş hava yarıkları açılmalı ve **%100 Flying-Probe E-Test** yapılmalıdır.

---

## 2️⃣ Malzeme Tedariki (BOM) — [`bom/`](bom/)
- [`bom/BMS_8S1P_FINAL_BOM_TR.xlsx`](bom/BMS_8S1P_FINAL_BOM_TR.xlsx) — **Rev 3.23**, 129 satır parça listesi (sipariş kodları **T sütununda** yer alır).

---

## 3️⃣ SMD Dizgi Koordinatları (Pick & Place) — [`pick_and_place/`](pick_and_place/)
- [`pick_and_place/PickPlace_ALL_Rev3_23.csv`](pick_and_place/PickPlace_ALL_Rev3_23.csv) — Toplam **358 bileşen**
- [`pick_and_place/PickPlace_Top_Rev3_23.csv`](pick_and_place/PickPlace_Top_Rev3_23.csv) — Üst yüz **284 bileşen**
- [`pick_and_place/PickPlace_Bottom_Rev3_23.csv`](pick_and_place/PickPlace_Bottom_Rev3_23.csv) — Alt yüz **74 bileşen**
- *Not:* `TP1–TP34`, `C_Y1` ve `J301` (DNP) ile cıvatalı güç padleri (`J1_BAT_P`, `J1_BAT_N`, `J2_PACK_N`) kasıtlı olarak dizgi listesinden çıkarılmıştır.

---

## 4️⃣ Montaj Çizimi & 5 Adet Bakır Şerit — [`assembly/`](assembly/)
- [`assembly/MONTAJ_CIZIMI_REV3_23.pdf`](assembly/MONTAJ_CIZIMI_REV3_23.pdf) — Çift yüzlü pin-1, polarite ve referans yerleşim çizimi (`26.12.2026`).
- [`assembly/BAKIR_SERITLER_REV3_23.pdf`](assembly/BAKIR_SERITLER_REV3_23.pdf) — 5 adet `1,0 mm` C11000 bakır şerit (A–E) 1:1 ölçekli şablonu.
- [`assembly/BAKIR_SERITLER_REV3_23.dxf`](assembly/BAKIR_SERITLER_REV3_23.dxf) — Lazer / CNC kesim dosyası.

---

## 5️⃣ Altium 26 Tasarım Kuralı Kontrolü (DRC) — [`drc/`](drc/)
- [`drc/Design Rule Check - BMS_8S1P_Avionics_Rev3.html`](drc/Design%20Rule%20Check%20-%20BMS_8S1P_Avionics_Rev3.html)
- **Sonuç:** `Violations Detected: 0` · `Warnings: 0` · `Waived Violations: 0` (26.12.2026, Altium 26 GUI Batch DRC).

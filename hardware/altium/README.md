# 🛠️ Altium Designer 26 Kaynak Projesi (Rev 3.23)

Bu klasör **BMS Rev 3.23** kartının eksiksiz Altium Designer kaynak projesini içerir. `.PrjPcb` dosyasının tüm bağıl yolları (`Schematics\`, `Libraries\`, `Libraries\3D_STEP\`) orijinal yapısıyla korunmuştur.

## 📂 İçerik

- **`BMS_8S1P_Avionics_Rev3.PrjPcb`** — Ana proje dosyası *(dosya adında `Rev3` yazar, içerik **Rev 3.23** son sürümüdür)*.
- **`BMS_8S1P_Avionics_Rev3.PcbDoc`** — 160 × 110 mm, 4 katmanlı, 0 DRC hatalı son PCB tasarımı.
- **Output Job Dosyaları (`.OutJob`):**
  - `BMS_Rev3_4_Production.OutJob` — Gerber RS-274X, Excellon Drill, Pick & Place, BOM çıktıları.
  - `BMS_Rev3_5_SchematicPDF.OutJob` — Aranabilir 7 sayfa şematik PDF çıktısı.
  - `BMS_Rev3_19_Visuals.OutJob` — 2B katman ve 3B kart görselleri.
  - `BMS_Rev3_23_DRC.OutJob` — Batch Design Rule Check raporu.
  - *Not:* `.OutJob` çıktı yolları ilk tasarım bilgisayarına göredir; yeni çıktı almadan önce çıktı klasörünü değiştirin.

### 📑 Şematik Sayfaları (`Schematics/`)

| Sayfa | Dosya Adı | Kapsam |
|---|---|---|
| 00 | `00_Sistem_Blok_Diyagrami.SchDoc` | Sistem genel blok şeması ve mimari akış |
| 01 | `01_Power_Stage_Protection_MOSFETs.SchDoc` | 12 × `IRFB4110` DSG/CHG MOSFET bankası, ön-şarj devresi, M5 güç padleri |
| 02 | `02_Layer2_Protection_GateDrivers.SchDoc` | Katman 2 donanımsal aşırı akım koruması (`INA240A3`, latch), `IR2110S` sürücüler, `Q_ACHG` |
| 03 | `03_MainPower_And_ActiveBalance.SchDoc` | `LM5164` / `TLV75533` besleme katı + 8 kanallı izole Share-Bus aktif dengeleme (`8 × MSD1278`) |
| 04 | `04_AFE_BQ76952_8S_CellMonitor.SchDoc` | `BQ76952PFBR` 8S hücre gerilim/sıcaklık izleme, `J201` / `J203` giriş filtreleri |
| 05 | `05_MCU_STM32G474_And_Debug.SchDoc` | Ana MCU (**`STM32G473VBT6`** takılır), 8 MHz kristal, SWD/UART hata ayıklama |
| 06 | `06_Isolated_CAN_And_TestPoints.SchDoc` | `ADM3053BRWZ` 2,5 kVrms izole CAN 2.0B (`J501 DB9`), ESD koruması ve 34 test noktası |

### 📚 Kütüphaneler ve 3B Modeller (`Libraries/`)
- **43 adet** `.SchLib` ve `.PcbLib` şematik/ayak izi kütüphanesi.
- **`Libraries/3D_STEP/`** altında **42 adet** gerçek bileşen 3B STEP (`.stp` / `.STEP`) modeli.

## 💡 KiCad ile Açma Notu
Altium Designer lisansınız yoksa **KiCad 8+** üzerinden `Dosya → KiCad Dışı Projeyi İçe Aktar → Altium Projesi` yoluyla `.PrjPcb` dosyası incelenebilir. Bu aktarım yolu proje için doğrulanmamıştır; aktarılan kopyayı doğrudan üretime göndermeyin, mutlaka [`../../docs/01_Sematik_7_Sayfa.pdf`](../../docs/01_Sematik_7_Sayfa.pdf) ile karşılaştırın.

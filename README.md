# 8S1P LiFePO₄ Aviyonik Akıllı BMS — Donanım & Yazılım (Rev 3.23)

[![Hardware Rev](https://img.shields.io/badge/Hardware-Rev%203.23-0284c7?style=flat-square)](#)
[![Altium DRC](https://img.shields.io/badge/Altium%2026%20DRC-0%20Violations%20%7C%200%20Warnings-16a34a?style=flat-square)](manufacturing/drc/Design%20Rule%20Check%20-%20BMS_8S1P_Avionics_Rev3.html)
[![Firmware](https://img.shields.io/badge/Firmware-STM32G4%20%7C%20FreeRTOS%20%7C%2022%20SIL%20Tests-0f766e?style=flat-square)](firmware/README.md)
[![PCB](https://img.shields.io/badge/PCB-160%C3%97110%20mm%20%7C%204--Layer%202oz%2F1oz-7c3aed?style=flat-square)](manufacturing/README.md)
[![3D Viewer](https://img.shields.io/badge/Interactive%203D-Canl%C4%B1%20Ba%C4%9Flant%C4%B1%20%C5%9Eemas%C4%B1-ea580c?style=flat-square)](https://yigityokus34.github.io/bms-8s1p-3d/)

**Gebze Teknik Üniversitesi (GTÜ) — ELM491 Bitirme Projesi** kapsamında havacılık / aviyonik gereksinimleri (**DO-311A / DO-160G**) gözetilerek geliştirilen **8S1P LiFePO₄ Akıllı Batarya Yönetim Sistemi (BMS)** projesinin eksiksiz **Donanım (Rev 3.23)** ve **Gömülü Yazılım (STM32G4 / FreeRTOS)** deposudur.

> **Not:** Kart henüz fiziksel olarak üretilmemiştir; donanım doğrulamaları Altium 26 DRC & benzetim sonuçlarına, yazılım doğrulamaları ise 22 adet host SIL / birim test paketine dayanmaktadır.

<p align="center">
  <img src="docs/preview_3d_board.png" alt="8S1P LiFePO4 BMS Rev 3.23 3B Kart Görünümü" width="820" />
</p>

🔗 **Etkileşimli 3B Kablolama ve Kutu Görünümü:** [https://yigityokus34.github.io/bms-8s1p-3d/](https://yigityokus34.github.io/bms-8s1p-3d/)

---

## 📁 Depo Yapısı (Donanım + Üretim + Yazılım)

Tüm proje dosyaları kullanım amacına göre **4 ana bölüme** ayrılmıştır:

```text
BMS-Bitirme/
├── README.md                                  # Proje özeti, teknik özellikler, donanım & yazılım rehberi
├── docs/                                      # Altium kurulu OLMADAN açılabilen PDF & görseller
│   ├── README.md
│   ├── 01_Sematik_7_Sayfa.pdf                 # Aranabilir (Ctrl+F) 7 sayfa devre şeması
│   ├── 02_PCB_Katmanlari.pdf                  # Üst/alt görünüm + L1–L4 bakır katmanları
│   ├── 03_Montaj_Cizimi.pdf                   # Güncel (26.12.2026) parça yerleşim & polarite çizimi
│   ├── 04_Parca_Listesi_BOM.pdf               # PDF malzeme listesi
│   └── preview_3d_board.png                   # Kartın 3B görünümü
├── hardware/
│   └── altium/                                # Eksiksiz Altium Designer 26 projesi (bağıl yollar korunmuştur)
│       ├── README.md
│       ├── BMS_8S1P_Avionics_Rev3.PrjPcb      # Ana Altium proje dosyası (içerik: Rev 3.23)
│       ├── BMS_8S1P_Avionics_Rev3.PcbDoc      # 4 katmanlı, 0 DRC hatalı PCB dosyası
│       ├── *.OutJob                           # Üretim, DRC, Şematik PDF ve Görsel OutJob dosyaları
│       ├── Schematics/                        # 7 × .SchDoc şematik sayfası
│       └── Libraries/                         # 43 × .SchLib/.PcbLib kütüphane + 42 × 3D_STEP model
├── manufacturing/                             # PCB üretimi (Fab) ve dizgi (PCBA) teslim paketi
│   ├── README.md
│   ├── FAB_AND_ASSEMBLY_NOTES_REV3_23.txt     # Detaylı TR/EN üretim ve montaj teknik şartnamesi
│   ├── gerbers/
│   │   ├── BMS_8S1P_Avionics_Rev3_23_GERBER_DRILL.zip   # Doğrudan PCB üreticisine yüklenecek hazır paket
│   │   └── layers/                            # ZIP içindeki 18 açık Gerber RS-274X + Excellon delik dosyası
│   ├── bom/
│   │   └── BMS_8S1P_FINAL_BOM_TR.xlsx         # Rev 3.23, 129 kalem tedarik & fiyatlı BOM
│   ├── pick_and_place/
│   │   ├── PickPlace_ALL_Rev3_23.csv          # Tüm SMT bileşen koordinatları (358 parça)
│   │   ├── PickPlace_Top_Rev3_23.csv          # Üst yüz dizgi (284 parça)
│   │   └── PickPlace_Bottom_Rev3_23.csv       # Alt yüz dizgi (74 parça)
│   ├── assembly/
│   │   ├── MONTAJ_CIZIMI_REV3_23.pdf          # Dizgi firması için polarite & pin-1 çizimi
│   │   ├── BAKIR_SERITLER_REV3_23.pdf         # 5 adet 1 mm bakır şerit (A–E) 1:1 şablonu
│   │   └── BAKIR_SERITLER_REV3_23.dxf         # Lazer / CNC kesim için DXF dosyası
│   └── drc/
│       └── Design Rule Check - BMS_8S1P_Avionics_Rev3.html  # Altium 26 DRC raporu (0 Hata, 0 Uyarı)
└── firmware/                                  # STM32G4 + FreeRTOS gömülü yazılım (kaynak: yenese/bms-firmware)
    ├── README.md
    ├── bms_firmware.ioc                       # STM32CubeMX / STM32CubeIDE yapılandırması
    ├── bms/                                   # Modüler BMS uygulama kodu (app, drivers, common, system)
    ├── Core/ & Drivers/ & Middlewares/        # STM32G4xx HAL, CMSIS ve FreeRTOS çekirdeği
    ├── docs/                                  # Yazılım mimarisi, CAN DBC (BMS_8S1P_Avionics.dbc), kart testleri
    └── test/                                  # 22 adet SIL / birim test paketi + sahte sürücüler (fakes/)
```

---

## ⚡ Donanım Özellikleri (`hardware/` & `manufacturing/`)

| Özellik | Değer / Mimarisi |
|---|---|
| **Batarya Konfigürasyonu** | 8S1P LiFePO₄ (`8 × ANR26650M1-B`), 26,4 V nominal · 2,5 Ah · 66 Wh |
| **Güç Topolojisi** | Ortak Artı / Anahtarlı Eksi (**Low-Side BMS**), 50 A sürekli / 120 A darbe |
| **Güç Anahtarlama Katı** | 12 × `IRFB4110` TO-220 MOSFET (6 paralel DSG + 6 paralel CHG) + Ön-Şarj devresi |
| **Katman 1 — AFE & İzleme** | `BQ76952PFBR` (8S hücre gerilimi, 3× harici NTC, dahili şönt `R_SH2` 0,5 mΩ) |
| **Katman 2 — Donanımsal Koruma** | Harici `0,1 mΩ` şönt (`R_SH1`) → `INA240A3` → Donanımsal karşılaştırıcı & kilit (Latch, >102 A) + `IR2110S` kapı sürücüleri + `Q_ACHG` aktif CHG çekme (<0,1 ms) |
| **Aktif Hücre Dengeleme** | 8 kanallı izole **Share-Bus** mimarisi (`8 × MSD1278-223MLD` 1:1 kuplajlı indüktör/trafo) |
| **Ana Mikrodenetleyici** | **`STM32G473VBT6`** (LQFP-100, 8 MHz kristal, SWD + UART hata ayıklama) |
| **Haberleşme & Yalıtım** | `ADM3053BRWZ` izole CAN 2.0B (`DB9 J501`), **7,4 mm yalıtım bariyeri** + **2 × 2,0 mm frezelenmiş hava yarığı** |
| **PCB Boyutu & Katman** | **160 × 110 × 1,60 mm**, 4 katman simetrik FR-4 (`Tg ≥ 170 °C`), **2 oz dış / 1 oz iç** bakır |
| **Termal Takviye** | Maskesiz pencerelere lehimlenen **5 adet 1,0 mm C11000 bakır şerit (A–E)** |
| **Tasarım Doğrulama (DRC)** | **304 net**, **1.180 delik** (1.174 PTH + 6 NPTH), **0 DRC Hatası, 0 Uyarı, 0 Ölü Bakır** |

---

## 💻 Gömülü Yazılım Mimarisi (`firmware/`)

Gömülü yazılım **STM32CubeIDE / FreeRTOS** tabanlı katmanlı bir mimariyle ([`yenese/bms-firmware`](https://github.com/yenese/bms-firmware), commit `c0ff5ea`) geliştirilmiş ve bu depoya **`firmware/`** klasörü altında eksiksiz olarak entegre edilmiştir.

<p align="center">
  <img src="firmware/docs/bms_yazilim_mimarisi_v3.png" alt="8S1P BMS Yazılım Mimarisi" width="780" />
</p>

| Modül (`firmware/bms/`) | Görev |
|---|---|
| `app/measurement/` | `BQ76952` AFE ve ADC okumaları, iletişim/CRC ve bayat veri geçerlilik denetimi |
| `app/protection/` | Katman 1 yazılımsal korumalar (gerilim, sıcaklık, $I^2t$ aşırı akım, şarj/deşarj izni) |
| `app/estimation/` | Genişletilmiş Kalman Filtresi (**EKF**) ile SoC ve kapasite tabanlı SoH kestirimi |
| `app/state_machine/` | Sistem durum makinesi ve MOSFET anahtarlama karar otoritesi |
| `app/balancing/` | 8 kanallı **Share-Bus** aktif hücre dengeleme algoritması |
| `app/supervisor/` | Sistem gözetmeni (`IWDG` watchdog, nabız ve durum LED'leri) |
| `app/comms/` | İzole CAN 2.0B telemetri/komut ([`BMS_8S1P_Avionics.dbc`](firmware/docs/BMS_8S1P_Avionics.dbc)) ve UART hata ayıklama CLI |
| `app/storage/` | Dahili Flash (Bank 2) kalıcı kayıt deposu |
| `drivers/` | `BQ76952` sürücüsü ve BSP katmanı (`ADC`, `CAN`, `Flash`, `GPIO`, `I2C`, `IWDG`, `PWM`, `UART`) |
| `test/` | **22 adet SIL / birim test paketi** (`app_*`, `bsp_*`, `drv_bq*`, `sys_*`) ve donanım taklitleri (`fakes/`) |

Ayrıntılar için [`firmware/README.md`](firmware/README.md), [`firmware/bms/README.md`](firmware/bms/README.md) ve [`firmware/docs/KART_TESTLERI.md`](firmware/docs/KART_TESTLERI.md) dosyalarına bakın.

---

## 🧩 4 Katmanlı PCB Yığın Yapısı (Stack-Up)

| Katman | Kalınlık / Malzeme | Görev |
|---|---|---|
| **L1 (Top)** | `70 µm` (**2 oz**) | Güç yolları, sinyal hatları, MOSFET/AFE/MCU/CAN bileşenleri |
| *Prepreg L1–L2* | `2 × 2116` cam kumaş, `0,21 mm ±10%` (`Dk = 4.2`) | Simetrik dielektrik yalıtım |
| **L2 (Inner 1)** | `35 µm` (**1 oz**) | Kontrol `GND` + `ISO_GND` (CAN) + üst bölgede güç düzlemleri (`S_FET`, `PACK_N`, `BAT_N_PWR`) |
| *Core L2–L3* | FR-4 `Tg ≥ 170 °C`, `1,04 mm ±10%` (`Dk = 4.4`) | Ana mekanik çekirdek |
| **L3 (Inner 2)** | `35 µm` (**1 oz**) | Sinyal, referans `GND` ve güç dönüş düzlemleri |
| *Prepreg L3–L4* | `2 × 2116` cam kumaş, `0,21 mm ±10%` (`Dk = 4.2`) | L1–L2 ile simetrik dielektrik |
| **L4 (Bottom)** | `70 µm` (**2 oz**) | Alt güç yolları, 5 bakır şerit pencereleri ve 74 adet alt yüz SMD bileşeni |

---

## 🚀 Hızlı Başlangıç

- **Altium olmadan inceleme:** Doğrudan [`docs/`](docs/README.md) klasöründeki PDF şema, PCB katmanları, montaj çizimi ve BOM dosyalarını açabilirsiniz.
- **Altium Designer 26:** [`hardware/altium/BMS_8S1P_Avionics_Rev3.PrjPcb`](hardware/altium/BMS_8S1P_Avionics_Rev3.PrjPcb) dosyasını açın (tüm şematik, kütüphane ve 3B STEP bağıl yolları eksiksiz korunmuştur).
- **STM32CubeIDE (Yazılım):** `File → Open Projects from File System` ile [`firmware/`](firmware/) klasörünü içe aktarın.
- **PCB Üretimi & Dizgi:** [`manufacturing/README.md`](manufacturing/README.md) ve [`manufacturing/FAB_AND_ASSEMBLY_NOTES_REV3_23.txt`](manufacturing/FAB_AND_ASSEMBLY_NOTES_REV3_23.txt) dosyalarını takip edin.

---

## ⚠️ Kritik Rev 3.23 Montaj & Tedarik Notları

- **Mikrodenetleyici:** Kartta **`STM32G473VBT6`** takılır. Şematik sayfa adındaki ve yazılım başlangıç projesindeki `STM32G474` referansı ilk tasarımdan kalmadır; BOM ve dizgi dosyaları günceldir.
- **Güncel Parça Değerleri:** **`R_PTO = 180 kΩ`** (`ERA-3AEB184V`) ve **`D6 = BAS16`** kullanılmalıdır (24.12.2026 tarihli eski çizimdeki `220 kΩ` / `BAT54` değerleri geçersizdir; bu depodaki 26.12.2026 tarihli tüm dosyalar birbirleriyle %100 uyumludur).
- **5 Bakır Şerit Zorunludur:** 50 A sürekli akım kapasitesi için `manufacturing/assembly/BAKIR_SERITLER_REV3_23.dxf` ile kesilen 5 adet `1,0 mm` bakır şerit (A–E) açık lehim maskesi pencerelerine dizgi aşamasında lehimlenmelidir. **`DD` bölgesi** (X 43–106 / Y 80–87,6) üzerindeki pencere çıplak bırakılır; şerit konmaz.
- **CAN Yalıtım Bariyeri:** `.GM1` katmanındaki **2 × 2,0 mm frezelenmiş hava yarıkları** üretici teklifinde yazılı olarak doğrulanmalı ve 7,4 mm yalıtım boşluğu bakırla köprülenmemelidir.
- **Güç Terminalleri:** `J1_BAT_P`, `J1_BAT_N` ve `J2_PACK_N` M5 cıvatalı kablo pabucu padleridir (5,30 mm PTH + 7 adet dikiş via); SMD dizgi makinesine verilmez.
- **Revizyon Kuralı:** Şema veya PCB üzerinde değişiklik yapılırsa Gerber, BOM ve Pick & Place dosyaları yeniden üretilmelidir.

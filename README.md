<p align="center">
  <img src="docs/images/banner.svg" alt="8S1P LiFePO4 Aviyonik Akıllı BMS" width="100%" />
</p>

<p align="center">
  <a href="manufacturing/drc/Design%20Rule%20Check%20-%20BMS_8S1P_Avionics_Rev3.html"><img src="docs/images/badges/badge_drc.svg" alt="Altium 26 DRC - 0 Hata 0 Uyarı" /></a>
  <a href="manufacturing/README.md"><img src="docs/images/badges/badge_pcb.svg" alt="PCB - 4 Katman 160x110 mm" /></a>
  <a href="firmware/README.md"><img src="docs/images/badges/badge_firmware.svg" alt="Firmware C - STM32G4 FreeRTOS" /></a>
  <a href="firmware/test"><img src="docs/images/badges/badge_tests.svg" alt="SIL Testleri - 22 Test Paketi" /></a>
  <a href="https://yigityokus34.github.io/bms-8s1p-3d/"><img src="docs/images/badges/badge_3d.svg" alt="3B Görünüm - Canlı Bağlantı Şeması" /></a>
</p>

<p align="center">
  <a href="#-sistem-mimarisi">Sistem Mimarisi</a> ·
  <a href="#-pcb-tasarımı-ve-katman-yapısı">PCB Tasarımı</a> ·
  <a href="#-topoloji-ve-benzetim-sonuçları">Benzetimler</a> ·
  <a href="#-gömülü-yazılım-c-ve-telemetri">Gömülü Yazılım (C)</a> ·
  <a href="#-depo-yapısı">Depo Yapısı</a> ·
  <a href="#-hızlı-başlangıç">Hızlı Başlangıç</a> ·
  <a href="#-proje-ekibi">Ekip</a>
</p>

---

# 8S1P LiFePO₄ Aviyonik Akıllı BMS - Donanım ve Yazılım

**Gebze Teknik Üniversitesi (GTÜ) - ELM491 Bitirme Projesi** kapsamında havacılık ve aviyonik gereksinimleri (**DO-311A / DO-160G**) gözetilerek geliştirilen **8S1P LiFePO₄ Akıllı Batarya Yönetim Sistemi (BMS)** projesinin eksiksiz **Donanım (Altium 26)**, **Üretim (Gerber / BOM / P&P)** ve **Gömülü C Yazılımı (STM32G4 / FreeRTOS)** deposudur.

> **Not:** Kart henüz fiziksel olarak üretilmemiştir; donanım doğrulamaları Altium 26 DRC ve LTspice benzetim sonuçlarına, gömülü yazılım doğrulamaları ise 22 adet host SIL / birim test paketine dayanmaktadır.

<p align="center">
  <img src="docs/preview_3d_board.png" alt="8S1P LiFePO4 Aviyonik BMS 3B Kart Görünümü" width="880" />
</p>

<p align="center">
  <strong>🔗 Tarayıcıda Etkileşimli 3B Kablolama ve Kutu Görünümü:</strong><br/>
  <a href="https://yigityokus34.github.io/bms-8s1p-3d/">https://yigityokus34.github.io/bms-8s1p-3d/</a>
</p>

---

## 🧭 Sistem Mimarisi

Kart; 8 seri LiFePO₄ hücreyi tek bir 4 katmanlı PCB üzerinde izler, iki bağımsız koruma katmanıyla korur, 8 kanallı izole **Share-Bus** devresiyle aktif dengeler ve **2,5 kVrms** galvanik yalıtımlı CAN 2.0B üzerinden aviyonik sisteme telemetri sunar.

<p align="center">
  <img src="docs/images/system_block_diagram.png" alt="8S1P LiFePO4 BMS Sistem Blok Diyagramı" width="880" />
</p>

### ⚡ Temel Teknik Özellikler

| Özellik | Değer / Mimari |
|---|---|
| **Batarya Paketi** | 8S1P LiFePO₄ (`8 × ANR26650M1-B`), 26,4 V nominal · 2,5 Ah · 66 Wh |
| **Güç Topolojisi** | Ortak Artı / Anahtarlı Eksi (**Low-Side BMS**), 50 A sürekli / 120 A darbe |
| **Güç Anahtarlama Katı** | 12 × `IRFB4110` TO-220 MOSFET (6 paralel DSG + 6 paralel CHG) + 10 Ω ön-şarj devresi |
| **Katman 1 - AFE & İzleme** | `BQ76952PFBR` (8S hücre gerilimi, 3× harici NTC, dahili şönt `R_SH2` 0,5 mΩ) |
| **Katman 2 - Donanımsal Koruma** | Harici `0,1 mΩ` şönt (`R_SH1`) -> `INA240A3` -> Donanımsal karşılaştırıcı & mandal (**102,4 A**, **0,81 µs** mandal, **1,42 µs** DSG kapanışı) |
| **Aktif Hücre Dengeleme** | 8 kanallı izole **Share-Bus** (`8 × MSD1278-223MLD` 1:1 kuplajlı indüktör/trafo) |
| **Ana Mikrodenetleyici** | **`STM32G473VBT6`** (LQFP-100, 8 MHz kristal, SWD + UART hata ayıklama) |
| **Haberleşme & Yalıtım** | `ADM3053BRWZ` izole CAN 2.0B (`DB9 J501`), **7,4 mm yalıtım bariyeri** + **2 × 2,0 mm frezelenmiş hava yarığı** |
| **PCB Boyutu & Katman** | **160 × 110 × 1,60 mm**, 4 katman simetrik FR-4 (`Tg >= 170 °C`), **2 oz dış / 1 oz iç** bakır |
| **Termal Takviye** | Maskesiz pencerelere lehimlenen **5 adet 1,0 mm C11000 bakır şerit (A-E)** |
| **Tasarım Doğrulama (DRC)** | **304 net**, **1.180 delik** (1.174 PTH + 6 NPTH), **0 DRC Hatası, 0 Uyarı, 0 Ölü Bakır** |

---

## 🧩 PCB Tasarımı ve Katman Yapısı

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/pcb_top_view.png" alt="PCB Üst Yüz - L1 Top 2 oz" width="100%" /><br/>
      <sub><strong>Üst Yüz (L1 Top - 2 oz):</strong> 12× MOSFET, 8× Share-Bus trafo, STM32G4, BQ76952 ve izole CAN bölgesi</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/pcb_bottom_view.png" alt="PCB Alt Yüz - L4 Bottom 2 oz" width="100%" /><br/>
      <sub><strong>Alt Yüz (L4 Bottom - 2 oz):</strong> 5 adet 1 mm bakır şerit lehimleme pencereleri ve 74 adet alt yüz SMD bileşeni</sub>
    </td>
  </tr>
</table>

| Katman | Kalınlık / Malzeme | Görev |
|---|---|---|
| **L1 (Top)** | `70 µm` (**2 oz**) | Güç yolları, sinyal hatları, MOSFET/AFE/MCU/CAN bileşenleri |
| *Prepreg L1-L2* | `2 × 2116` cam kumaş, `0,21 mm ±10%` (`Dk = 4.2`) | Simetrik dielektrik yalıtım |
| **L2 (Inner 1)** | `35 µm` (**1 oz**) | Kontrol `GND` + `ISO_GND` (CAN) + üst bölgede güç düzlemleri (`S_FET`, `PACK_N`, `BAT_N_PWR`) |
| *Core L2-L3* | FR-4 `Tg >= 170 °C`, `1,04 mm ±10%` (`Dk = 4.4`) | Ana mekanik çekirdek |
| **L3 (Inner 2)** | `35 µm` (**1 oz**) | Sinyal, referans `GND` ve güç dönüş düzlemleri |
| *Prepreg L3-L4* | `2 × 2116` cam kumaş, `0,21 mm ±10%` (`Dk = 4.2`) | L1-L2 ile simetrik dielektrik |
| **L4 (Bottom)** | `70 µm` (**2 oz**) | Alt güç yolları, 5 bakır şerit pencereleri ve 74 adet alt yüz SMD bileşeni |

---

## 📊 Topoloji ve Benzetim Sonuçları

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/power_stage_topology.png" alt="Güç Anahtarlama Katı Topolojisi" width="100%" /><br/>
      <sub><strong>Güç Anahtarlama Katı:</strong> 6× DSG + 6× CHG paralel IRFB4110, IR2110S sürücü ve aktif CHG seviye kaydırıcı</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/layer2_short_circuit_sim.png" alt="Katman 2 Aşırı Akım Koruma Tepkisi" width="100%" /><br/>
      <sub><strong>Katman 2 Donanımsal Koruma:</strong> 102,4 A eşik aşımında 0,81 µs mandal ve 1,42 µs DSG kapanışı</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/share_bus_topology.png" alt="Share-Bus Aktif Dengeleme Topolojisi" width="100%" /><br/>
      <sub><strong>Share-Bus Aktif Dengeleme:</strong> 8 kanal izole 1:1 (22 µH) kuplajlı indüktör ve RC sönümleme ağı</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/share_bus_simulation.png" alt="Share-Bus LTspice Benzetimi" width="100%" /><br/>
      <sub><strong>Aktif Dengeleme Benzetimi:</strong> Dolu hücreden (3,45 V) zayıf hücreye (3,15 V) enerji aktarımı</sub>
    </td>
  </tr>
</table>

<details>
  <summary><strong>📡 İzole CAN 2.0B Fiziksel Katman Benzetimini Göster (ISO 11898-2 · 1,970 V)</strong></summary>
  <br/>
  <p align="center">
    <img src="docs/images/can_bus_simulation.png" alt="İzole CAN 2.0B Diferansiyel Sinyal Benzetimi" width="760" /><br/>
    <sub><strong>İzole CAN 2.0B (ADM3053BRWZ):</strong> 120 Ω split sonlandırma ve ortak mod bobini ile 1,970 V baskın fark gerilimi</sub>
  </p>
</details>

---

## 💻 Gömülü Yazılım (C) ve Telemetri

Gömülü yazılım **C dili** ile **STM32CubeIDE / FreeRTOS** üzerinde donanımdan soyutlanmış katmanlı mimariyle ([`yenese/bms-firmware`](https://github.com/yenese/bms-firmware), commit `c0ff5ea`) geliştirilmiş ve **`firmware/`** klasörüne entegre edilmiştir.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="firmware/docs/bms_yazilim_mimarisi_v3.png" alt="8S1P BMS Gömülü Yazılım Mimarisi" width="100%" /><br/>
      <sub><strong>Gömülü Yazılım Mimarisi:</strong> FreeRTOS görevleri, uygulama katmanı, BQ76952 & BSP sürücü ayrımı</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/bms_telemetry_ui.png" alt="BMS 8S1P Telemetri Arayüzü" width="100%" /><br/>
      <sub><strong>Canlı İzleme & Telemetri Konsepti:</strong> 8S hücre gerilimleri, SoC/SoH, DSG/CHG ve Katman 2 durumu</sub>
    </td>
  </tr>
</table>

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

## 📁 Depo Yapısı

```text
BMS-Bitirme/
├── README.md                                  # Proje özeti, görseller, donanım ve yazılım rehberi
├── docs/                                      # Altium kurulu OLMADAN açılabilen PDF'ler ve görseller
│   ├── README.md
│   ├── 01_Sematik_7_Sayfa.pdf                 # Aranabilir (Ctrl+F) 7 sayfa devre şeması
│   ├── 02_PCB_Katmanlari.pdf                  # Üst/alt görünüm + L1-L4 bakır katmanları
│   ├── 03_Montaj_Cizimi.pdf                   # Güncel (26.12.2026) parça yerleşim ve polarite çizimi
│   ├── 04_Parca_Listesi_BOM.pdf               # PDF malzeme listesi
│   ├── preview_3d_board.png                   # Kartın 3B görünümü
│   └── images/                                # Banner, vektör rozetler, PCB ve benzetim grafikleri
├── hardware/
│   └── altium/                                # Eksiksiz Altium Designer 26 projesi (bağıl yollar korunmuştur)
│       ├── README.md
│       ├── BMS_8S1P_Avionics_Rev3.PrjPcb      # Ana Altium proje dosyası
│       ├── BMS_8S1P_Avionics_Rev3.PcbDoc      # 4 katmanlı, 0 DRC hatalı PCB dosyası
│       ├── *.OutJob                           # Üretim, DRC, Şematik PDF ve Görsel OutJob dosyaları
│       ├── Schematics/                        # 7 × .SchDoc şematik sayfası
│       └── Libraries/                         # 43 × .SchLib/.PcbLib kütüphane + 42 × 3D_STEP model
├── manufacturing/                             # PCB üretimi (Fab) ve dizgi (PCBA) teslim paketi
│   ├── README.md
│   ├── FAB_AND_ASSEMBLY_NOTES_REV3_23.txt     # Detaylı TR/EN üretim ve montaj teknik şartnamesi
│   ├── gerbers/                               # Hazır üretici ZIP + layers/ altında açık 18 Gerber/Drill dosyası
│   ├── bom/                                   # 129 kalem tedarik ve fiyatlı Excel BOM
│   ├── pick_and_place/                        # ALL (358), Top (284) ve Bottom (74) CSV koordinatları
│   ├── assembly/                              # Montaj çizimi PDF + 5 bakır şerit 1:1 PDF ve DXF
│   └── drc/                                   # Altium 26 Batch DRC HTML raporu (0 Hata, 0 Uyarı)
└── firmware/                                  # STM32G4 + FreeRTOS gömülü C yazılımı (yenese/bms-firmware)
    ├── README.md
    ├── bms_firmware.ioc                       # STM32CubeMX / STM32CubeIDE yapılandırması
    ├── bms/                                   # Modüler BMS C uygulama kodu (app, drivers, common, system)
    ├── Core/ & Drivers/ & Middlewares/        # STM32G4xx HAL, CMSIS ve FreeRTOS çekirdeği
    ├── docs/                                  # Yazılım mimarisi, CAN DBC, kart testleri
    └── test/                                  # 22 adet SIL / birim test paketi + sahte sürücüler
```

---

## 🚀 Hızlı Başlangıç

- **Altium olmadan inceleme:** Doğrudan [`docs/`](docs/README.md) klasöründeki PDF şema, PCB katmanları, montaj çizimi ve BOM dosyalarını açabilirsiniz.
- **Altium Designer 26:** [`hardware/altium/BMS_8S1P_Avionics_Rev3.PrjPcb`](hardware/altium/BMS_8S1P_Avionics_Rev3.PrjPcb) dosyasını açın (tüm şematik, kütüphane ve 3B STEP bağıl yolları eksiksiz korunmuştur).
- **STM32CubeIDE (Yazılım):** `File -> Open Projects from File System` ile [`firmware/`](firmware/) klasörünü içe aktarın.
- **PCB Üretimi ve Dizgi:** [`manufacturing/README.md`](manufacturing/README.md) ve [`manufacturing/FAB_AND_ASSEMBLY_NOTES_REV3_23.txt`](manufacturing/FAB_AND_ASSEMBLY_NOTES_REV3_23.txt) dosyalarını takip edin.

---

## ⚠️ Kritik Montaj ve Tedarik Notları

- **Mikrodenetleyici:** Kartta **`STM32G473VBT6`** takılır. Şematik sayfa adındaki ve yazılım başlangıç projesindeki `STM32G474` referansı ilk tasarımdan kalmadır; BOM ve dizgi dosyaları günceldir.
- **Güncel Parça Değerleri:** **`R_PTO = 180 kΩ`** (`ERA-3AEB184V`) ve **`D6 = BAS16`** kullanılmalıdır (24.12.2026 tarihli eski çizimdeki `220 kΩ` / `BAT54` değerleri geçersizdir; bu depodaki 26.12.2026 tarihli tüm dosyalar birbirleriyle %100 uyumludur).
- **5 Bakır Şerit Zorunludur:** 50 A sürekli akım kapasitesi için `manufacturing/assembly/BAKIR_SERITLER_REV3_23.dxf` ile kesilen 5 adet `1,0 mm` bakır şerit (A-E) açık lehim maskesi pencerelerine dizgi aşamasında lehimlenmelidir. **`DD` bölgesi** (X 43-106 / Y 80-87,6) üzerindeki pencere çıplak bırakılır; şerit konmaz.
- **CAN Yalıtım Bariyeri:** `.GM1` katmanındaki **2 × 2,0 mm frezelenmiş hava yarıkları** üretici teklifinde yazılı olarak doğrulanmalı ve 7,4 mm yalıtım boşluğu bakırla köprülenmemelidir.
- **Güç Terminalleri:** `J1_BAT_P`, `J1_BAT_N` ve `J2_PACK_N` M5 cıvatalı kablo pabucu padleridir (5,30 mm PTH + 7 adet dikiş via); SMD dizgi makinesine verilmez.
- **Revizyon Kuralı:** Şema veya PCB üzerinde değişiklik yapılırsa Gerber, BOM ve Pick & Place dosyaları yeniden üretilmelidir.

---

## 👥 Proje Ekibi

**Gebze Teknik Üniversitesi - Elektronik Mühendisliği (ELM491 Bitirme Projesi)**

- **Mert Tuna Albayrak**
- **Murat Yiğit Yokuş**
- **Oğuzhan Dik**
- **Yunus Emre Büyükyılmaz**

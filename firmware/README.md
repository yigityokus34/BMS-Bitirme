# 💻 BMS Firmware - STM32G4 + BQ76952 (FreeRTOS / C)

8S1P LiFePO₄ Aviyonik Akıllı BMS gömülü C yazılımı.  
**Kaynak Depo:** [`yenese/bms-firmware`](https://github.com/yenese/bms-firmware) *(commit `c0ff5ea`)*

> Proje uygulama kodu **`bms/`** altında modüler olarak ayrılmıştır ([`bms/README.md`](bms/README.md)).

## 📂 Klasör Özeti

- **`bms/`** - Donanımdan soyutlanmış BMS uygulama katmanı (`measurement`, `protection`, `estimation` EKF SoC/SoH, `state_machine`, `balancing`, `supervisor`, `comms` CAN/CLI, `storage`), `BQ76952` + BSP sürücüleri (`drivers/`), ortak tanımlar (`common/`) ve RTOS köprüsü (`system/`).
- **`Core/`, `Drivers/`, `Middlewares/`** - STM32CubeMX tarafından üretilen STM32G4xx HAL, CMSIS ve FreeRTOS çekirdek dosyaları.
- **`test/`** - 22 adet SIL / birim test paketi (`test/suites/`) ve donanım sahte sürücüleri (`test/fakes/`).
- **`docs/`** - Yazılım mimarisi diyagramı (`bms_yazilim_mimarisi_v3.png`), CAN veritabanı (`BMS_8S1P_Avionics.dbc`), kart test prosedürleri ve bekleyen kararlar:
  - Kalan işler ve bekleyen kararlar: [`docs/SONRA_BAKILACAK_KARARLAR.md`](docs/SONRA_BAKILACAK_KARARLAR.md)
  - Kart testleri ve şartname kabul maddeleri: [`docs/KART_TESTLERI.md`](docs/KART_TESTLERI.md)
  - Ana bilgisayar / geliştirme notları: [`docs/ANA_BILGISAYAR_NOTLARI.md`](docs/ANA_BILGISAYAR_NOTLARI.md)

## 🛠️ STM32CubeIDE ile Açma

1. STM32CubeIDE'de `File -> Open Projects from File System...` yolunu açın.
2. Bu `firmware/` klasörünü seçerek projeyi doğrudan içe aktarın (`.project`, `.cproject`, `.settings` ve `bms_firmware.ioc` korunmuştur).
3. Donanım şeması, PCB ve üretim dosyaları için ana depoya dönün: [`../README.md`](../README.md).

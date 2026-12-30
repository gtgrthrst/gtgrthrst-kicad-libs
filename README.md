# 自製 KiCad 元件與 3D 模型

作者：[gtgrthrst](https://github.com/gtgrthrst)

這個分享包收錄 16 個 KiCad 元件，共 21 個封裝，適用於 KiCad 10（各元件來源見「授權與來源聲明」）。每個元件都提供電路圖符號、PCB 封裝、STEP 與 WRL 3D 模型，以及預覽圖和封裝圖。

打包好的 zip（含去掉預覽圖的精簡版）可到 [Releases](../../releases) 下載；中文安裝教學與元件介紹請見[阿好伯分享天地](https://blog.aiot.nexus/posts/gtgrthrst-kicad-library/)。

![所有元件預覽](preview.png)

## 元件總覽

| 預覽 | 元件 | 尺寸 | 檔案 | 來源與說明 |
|---|---|---|---|---|
| <img src="parts/SCD40_Module/preview/iso.png" alt="SCD40_Module" width="140"> | **SCD40_Module**<br>紫色 SCD40 二氧化碳感測模組 | 21.6 × 13.4 mm（模組 PCB）；含排針高 10.6 mm | [符號](parts/SCD40_Module/SCD40_Module.kicad_sym)<br>封裝：[SCD40_Module_1x04_P2.54](parts/SCD40_Module/SCD40_Module.pretty/SCD40_Module_1x04_P2.54.kicad_mod)、[SCD40_Module_1x04_P2.54_Back](parts/SCD40_Module/SCD40_Module.pretty/SCD40_Module_1x04_P2.54_Back.kicad_mod)<br>3D：[SCD40_Module.step](parts/SCD40_Module/3d/SCD40_Module.step)、[SCD40_Module.wrl](parts/SCD40_Module/3d/SCD40_Module.wrl)、[SCD40_Module_Back.wrl](parts/SCD40_Module/3d/SCD40_Module_Back.wrl)<br>[俯視](parts/SCD40_Module/preview/top.png) · [等角](parts/SCD40_Module/preview/iso.png) · [封裝圖](parts/SCD40_Module/preview/footprint.png) · [背面安裝](parts/SCD40_Module/preview/back_bottom.png) | [Pico W 3.2 吋螢幕 CO2 監測器](https://github.com/gtgrthrst/picow-scd40-tft)<br>自製模型。另附背面安裝封裝（僅 WRL），詳見使用注意事項。 |
| <img src="parts/TFT32_ST7789/preview/iso.png" alt="TFT32_ST7789" width="140"> | **TFT32_ST7789**<br>3.2 吋 ST7789 彩色螢幕 | 55.04 × 77.70 mm（螢幕本體） | [符號](parts/TFT32_ST7789/TFT32_ST7789.kicad_sym)<br>封裝：[TFT32_ST7789_Module](parts/TFT32_ST7789/TFT32_ST7789.pretty/TFT32_ST7789_Module.kicad_mod)、[TFT32_ST7789_FPC](parts/TFT32_ST7789/TFT32_ST7789.pretty/TFT32_ST7789_FPC.kicad_mod)、[TFT32_ST7789_Module_Flat](parts/TFT32_ST7789/TFT32_ST7789.pretty/TFT32_ST7789_Module_Flat.kicad_mod)<br>3D：[TFT32_ST7789.step](parts/TFT32_ST7789/3d/TFT32_ST7789.step)、[TFT32_ST7789.wrl](parts/TFT32_ST7789/3d/TFT32_ST7789.wrl)<br>[俯視](parts/TFT32_ST7789/preview/top.png) · [等角](parts/TFT32_ST7789/preview/iso.png) · [封裝圖](parts/TFT32_ST7789/preview/footprint.png) | [Pico W 3.2 吋螢幕 CO2 監測器](https://github.com/gtgrthrst/picow-scd40-tft)<br>自製模型。另附獨立 FPC 焊盤及排線展開的參考封裝，此二者未附加 3D 模型。 |
| <img src="parts/E220-900M22S/preview/iso.png" alt="E220-900M22S" width="140"> | **E220-900M22S**<br>EBYTE E220-900M22S SPI LoRa 模組 | 14 × 20 × 3.0 mm（模組本體） | [符號](parts/E220-900M22S/E220-900M22S.kicad_sym)<br>封裝：[E220-900M22S](parts/E220-900M22S/E220-900M22S.pretty/E220-900M22S.kicad_mod)、[E220-900M22S_ComboB](parts/E220-900M22S/E220-900M22S.pretty/E220-900M22S_ComboB.kicad_mod)<br>3D：[E220-900M22S.step](parts/E220-900M22S/3d/E220-900M22S.step)、[E220-900M22S.wrl](parts/E220-900M22S/3d/E220-900M22S.wrl)<br>[俯視](parts/E220-900M22S/preview/top.png) · [等角](parts/E220-900M22S/preview/iso.png) · [封裝圖](parts/E220-900M22S/preview/footprint.png) | EBYTE E220 LoRa 模組 KiCad 元件庫<br>自製模型。另附 LoRa 三選一轉接板用的 ComboB 封裝。 |
| <img src="parts/E220-900T22S/preview/iso.png" alt="E220-900T22S" width="140"> | **E220-900T22S**<br>EBYTE E220-900T22S UART LoRa 模組 | 16 × 26 × 3.0 mm（模組本體） | [符號](parts/E220-900T22S/E220-900T22S.kicad_sym)<br>封裝：[E220-900T22S](parts/E220-900T22S/E220-900T22S.pretty/E220-900T22S.kicad_mod)、[E220-900T22S_ComboB](parts/E220-900T22S/E220-900T22S.pretty/E220-900T22S_ComboB.kicad_mod)<br>3D：[E220-900T22S.step](parts/E220-900T22S/3d/E220-900T22S.step)、[E220-900T22S.wrl](parts/E220-900T22S/3d/E220-900T22S.wrl)<br>[俯視](parts/E220-900T22S/preview/top.png) · [等角](parts/E220-900T22S/preview/iso.png) · [封裝圖](parts/E220-900T22S/preview/footprint.png) | EBYTE E220 LoRa 模組 KiCad 元件庫<br>自製模型。另附 LoRa 三選一轉接板用的 ComboB 封裝；未收錄 EBYTE 官方模型。 |
| <img src="parts/PM5A_SSR/preview/iso.png" alt="PM5A_SSR" width="140"> | **PM5A_SSR**<br>PM5A 固態繼電器 | 43.5 × 12.0 × 25.8 mm（本體） | [符號](parts/PM5A_SSR/PM5A_SSR.kicad_sym)<br>封裝：[PM5A_SSR](parts/PM5A_SSR/PM5A_SSR.pretty/PM5A_SSR.kicad_mod)<br>3D：[PM5A_SSR.step](parts/PM5A_SSR/3d/PM5A_SSR.step)、[PM5A_SSR.wrl](parts/PM5A_SSR/3d/PM5A_SSR.wrl)<br>[俯視](parts/PM5A_SSR/preview/top.png) · [等角](parts/PM5A_SSR/preview/iso.png) · [封裝圖](parts/PM5A_SSR/preview/footprint.png) | 液氮溫度感測添加控制器 V2<br>自製模型。 |
| <img src="parts/USB3.0_BF_90/preview/iso.png" alt="USB3.0_BF_90" width="140"> | **USB3.0_BF_90**<br>USB 3.0 Type-B 90 度母座 | 12.0 × 18.3 × 12.2 mm（本體） | [符號](parts/USB3.0_BF_90/USB3.0_BF_90.kicad_sym)<br>封裝：[USB3.0_BF_90](parts/USB3.0_BF_90/USB3.0_BF_90.pretty/USB3.0_BF_90.kicad_mod)<br>3D：[USB3.0_BF_90.step](parts/USB3.0_BF_90/3d/USB3.0_BF_90.step)、[USB3.0_BF_90.wrl](parts/USB3.0_BF_90/3d/USB3.0_BF_90.wrl)<br>[俯視](parts/USB3.0_BF_90/preview/top.png) · [等角](parts/USB3.0_BF_90/preview/iso.png) · [封裝圖](parts/USB3.0_BF_90/preview/footprint.png) | 液氮溫度感測添加控制器 V2<br>自製模型。 |
| <img src="parts/CH340E_TTL_Module/preview/iso.png" alt="CH340E_TTL_Module" width="140"> | **CH340E_TTL_Module**<br>CH340E USB 轉 TTL 模組 | 14.86 × 11.50 mm（模組本體） | [符號](parts/CH340E_TTL_Module/CH340E_TTL_Module.kicad_sym)<br>封裝：[CH340E_TTL_Module](parts/CH340E_TTL_Module/CH340E_TTL_Module.pretty/CH340E_TTL_Module.kicad_mod)<br>3D：[CH340E_TTL_Module.step](parts/CH340E_TTL_Module/3d/CH340E_TTL_Module.step)、[CH340E_TTL_Module.wrl](parts/CH340E_TTL_Module/3d/CH340E_TTL_Module.wrl)<br>[俯視](parts/CH340E_TTL_Module/preview/top.png) · [等角](parts/CH340E_TTL_Module/preview/iso.png) · [封裝圖](parts/CH340E_TTL_Module/preview/footprint.png) | 液氮溫度感測添加控制器 V2<br>自製模型。 |
| <img src="parts/2EDGK_4pin_5.08/preview/iso.png" alt="2EDGK_4pin_5.08" width="140"> | **2EDGK_4pin_5.08**<br>2EDGK 4-pin 5.08 mm 可插拔端子 | 35.0 × 23.5 × 15.0 mm（模型本體） | [符號](parts/2EDGK_4pin_5.08/2EDGK_4pin_5.08.kicad_sym)<br>封裝：[2EDGK_4pin_5.08](parts/2EDGK_4pin_5.08/2EDGK_4pin_5.08.pretty/2EDGK_4pin_5.08.kicad_mod)<br>3D：[2EDGK_4pin_5.08.step](parts/2EDGK_4pin_5.08/3d/2EDGK_4pin_5.08.step)、[2EDGK_4pin_5.08.wrl](parts/2EDGK_4pin_5.08/3d/2EDGK_4pin_5.08.wrl)<br>[俯視](parts/2EDGK_4pin_5.08/preview/top.png) · [等角](parts/2EDGK_4pin_5.08/preview/iso.png) · [封裝圖](parts/2EDGK_4pin_5.08/preview/footprint.png) | 液氮溫度感測添加控制器 V2<br>自製模型。 |
| <img src="parts/BP5N_2025_AC220to5V/preview/iso.png" alt="BP5N_2025_AC220to5V" width="140"> | **BP5N_2025_AC220to5V**<br>BP5N-2025 AC 轉 DC 5V 電源模組 | 25 × 20 mm（模組）；板上高度 15.1 mm | [符號](parts/BP5N_2025_AC220to5V/BP5N_2025_AC220to5V.kicad_sym)<br>封裝：[BP5N_2025_AC220to5V](parts/BP5N_2025_AC220to5V/BP5N_2025_AC220to5V.pretty/BP5N_2025_AC220to5V.kicad_mod)<br>3D：[BP5N_2025_AC220to5V.step](parts/BP5N_2025_AC220to5V/3d/BP5N_2025_AC220to5V.step)、[BP5N_2025_AC220to5V.wrl](parts/BP5N_2025_AC220to5V/3d/BP5N_2025_AC220to5V.wrl)<br>[俯視](parts/BP5N_2025_AC220to5V/preview/top.png) · [等角](parts/BP5N_2025_AC220to5V/preview/iso.png) · [封裝圖](parts/BP5N_2025_AC220to5V/preview/footprint.png) | 液氮溫度感測添加控制器 V2<br>自製模型。 |
| <img src="parts/MAX31856_Module/preview/iso.png" alt="MAX31856_Module" width="140"> | **MAX31856_Module**<br>MAX31856 熱電偶模組 | 21 × 23.5 mm（模組）；板上高度 14.14 mm | [符號](parts/MAX31856_Module/MAX31856_Module.kicad_sym)<br>封裝：[MAX31856_Module](parts/MAX31856_Module/MAX31856_Module.pretty/MAX31856_Module.kicad_mod)<br>3D：[MAX31856_Module.step](parts/MAX31856_Module/3d/MAX31856_Module.step)、[MAX31856_Module.wrl](parts/MAX31856_Module/3d/MAX31856_Module.wrl)<br>[俯視](parts/MAX31856_Module/preview/top.png) · [等角](parts/MAX31856_Module/preview/iso.png) · [封裝圖](parts/MAX31856_Module/preview/footprint.png) | 液氮溫度感測添加控制器 V2<br>自製模型。 |
| <img src="parts/SSD1306_I2C/preview/iso.png" alt="SSD1306_I2C" width="140"> | **SSD1306_I2C**<br>0.96 吋 SSD1306 I2C OLED 螢幕 | 27.2 × 27.1 mm（模組）；板上高度 5.64 mm | [符號](parts/SSD1306_I2C/SSD1306_I2C.kicad_sym)<br>封裝：[SSD1306_I2C](parts/SSD1306_I2C/SSD1306_I2C.pretty/SSD1306_I2C.kicad_mod)<br>3D：[SSD1306_I2C.step](parts/SSD1306_I2C/3d/SSD1306_I2C.step)、[SSD1306_I2C.wrl](parts/SSD1306_I2C/3d/SSD1306_I2C.wrl)<br>[俯視](parts/SSD1306_I2C/preview/top.png) · [等角](parts/SSD1306_I2C/preview/iso.png) · [封裝圖](parts/SSD1306_I2C/preview/footprint.png) | 液氮溫度感測添加控制器 V2<br>自製模型。 |
| <img src="parts/15EDGR-3.81-4P/preview/iso.png" alt="15EDGR-3.81-4P" width="140"> | **15EDGR-3.81-4P**<br>15EDGR 4-pin 3.81 mm 彎角端子 | 16.04 × 9.2 × 7.0 mm（本體） | [符號](parts/15EDGR-3.81-4P/15EDGR-3.81-4P.kicad_sym)<br>封裝：[I2C_Sensor_Socket_1x04_P3.81_14.5x9](parts/15EDGR-3.81-4P/15EDGR-3.81-4P.pretty/I2C_Sensor_Socket_1x04_P3.81_14.5x9.kicad_mod)<br>3D：[15EDGR-3.81-4P.step](parts/15EDGR-3.81-4P/3d/15EDGR-3.81-4P.step)、[15EDGR-3.81-4P.wrl](parts/15EDGR-3.81-4P/3d/15EDGR-3.81-4P.wrl)<br>[俯視](parts/15EDGR-3.81-4P/preview/top.png) · [等角](parts/15EDGR-3.81-4P/preview/iso.png) · [封裝圖](parts/15EDGR-3.81-4P/preview/footprint.png) | [Pico W 3.2 吋螢幕 CO2 監測器](https://github.com/gtgrthrst/picow-scd40-tft)<br>自製模型。 |
| <img src="parts/PinHeader_1x14_P1.25mm_Vertical/preview/iso.png" alt="PinHeader_1x14_P1.25mm_Vertical" width="140"> | **PinHeader_1x14_P1.25mm_Vertical**<br>1×14 1.25 mm 直立排針 | 2.0 × 17.5 mm；板上高度 0.8 mm | [符號](parts/PinHeader_1x14_P1.25mm_Vertical/PinHeader_1x14_P1.25mm_Vertical.kicad_sym)<br>封裝：[PinHeader_1x14_P1.25mm_Vertical](parts/PinHeader_1x14_P1.25mm_Vertical/PinHeader_1x14_P1.25mm_Vertical.pretty/PinHeader_1x14_P1.25mm_Vertical.kicad_mod)<br>3D：[PinHeader_1x14_P1.25mm_Vertical.step](parts/PinHeader_1x14_P1.25mm_Vertical/3d/PinHeader_1x14_P1.25mm_Vertical.step)、[PinHeader_1x14_P1.25mm_Vertical.wrl](parts/PinHeader_1x14_P1.25mm_Vertical/3d/PinHeader_1x14_P1.25mm_Vertical.wrl)<br>[俯視](parts/PinHeader_1x14_P1.25mm_Vertical/preview/top.png) · [等角](parts/PinHeader_1x14_P1.25mm_Vertical/preview/iso.png) · [封裝圖](parts/PinHeader_1x14_P1.25mm_Vertical/preview/footprint.png) | nRF9151 行動通訊與 GNSS 通用模組<br>自製簡化模型；STEP 是整理本分享包時依 WRL 幾何形狀建立。 |
| <img src="parts/PinHeader_1x20_P1.25mm_Vertical/preview/iso.png" alt="PinHeader_1x20_P1.25mm_Vertical" width="140"> | **PinHeader_1x20_P1.25mm_Vertical**<br>1×20 1.25 mm 直立排針 | 2.0 × 25.0 mm；板上高度 0.8 mm | [符號](parts/PinHeader_1x20_P1.25mm_Vertical/PinHeader_1x20_P1.25mm_Vertical.kicad_sym)<br>封裝：[PinHeader_1x20_P1.25mm_Vertical](parts/PinHeader_1x20_P1.25mm_Vertical/PinHeader_1x20_P1.25mm_Vertical.pretty/PinHeader_1x20_P1.25mm_Vertical.kicad_mod)<br>3D：[PinHeader_1x20_P1.25mm_Vertical.step](parts/PinHeader_1x20_P1.25mm_Vertical/3d/PinHeader_1x20_P1.25mm_Vertical.step)、[PinHeader_1x20_P1.25mm_Vertical.wrl](parts/PinHeader_1x20_P1.25mm_Vertical/3d/PinHeader_1x20_P1.25mm_Vertical.wrl)<br>[俯視](parts/PinHeader_1x20_P1.25mm_Vertical/preview/top.png) · [等角](parts/PinHeader_1x20_P1.25mm_Vertical/preview/iso.png) · [封裝圖](parts/PinHeader_1x20_P1.25mm_Vertical/preview/footprint.png) | nRF9151 行動通訊與 GNSS 通用模組<br>自製簡化模型；STEP 是整理本分享包時依 WRL 幾何形狀建立。 |
| <img src="parts/PinHeader_2x06_P2.54mm_Vertical/preview/iso.png" alt="PinHeader_2x06_P2.54mm_Vertical" width="140"> | **PinHeader_2x06_P2.54mm_Vertical**<br>2×6 2.54 mm 直立排針 | 15.24 × 5.08 mm；板上高度 8.5 mm | [符號](parts/PinHeader_2x06_P2.54mm_Vertical/PinHeader_2x06_P2.54mm_Vertical.kicad_sym)<br>封裝：[PinHeader_2x06_P2.54mm_Vertical](parts/PinHeader_2x06_P2.54mm_Vertical/PinHeader_2x06_P2.54mm_Vertical.pretty/PinHeader_2x06_P2.54mm_Vertical.kicad_mod)<br>3D：[PinHeader_2x06_P2.54mm_Vertical.step](parts/PinHeader_2x06_P2.54mm_Vertical/3d/PinHeader_2x06_P2.54mm_Vertical.step)、[PinHeader_2x06_P2.54mm_Vertical.wrl](parts/PinHeader_2x06_P2.54mm_Vertical/3d/PinHeader_2x06_P2.54mm_Vertical.wrl)<br>[俯視](parts/PinHeader_2x06_P2.54mm_Vertical/preview/top.png) · [等角](parts/PinHeader_2x06_P2.54mm_Vertical/preview/iso.png) · [封裝圖](parts/PinHeader_2x06_P2.54mm_Vertical/preview/footprint.png) | nRF9151 行動通訊與 GNSS 通用模組<br>自製簡化模型；STEP 是整理本分享包時依 WRL 幾何形狀建立。 |
| <img src="parts/SIM-SMD_NANO-SIM-7P-H1.37/preview/iso.png" alt="SIM-SMD_NANO-SIM-7P-H1.37" width="140"> | **SIM-SMD_NANO-SIM-7P-H1.37**<br>Nano-SIM 7-pin 卡座 | 12.4 × 13.96 × 1.35 mm（簡化模型） | [符號](parts/SIM-SMD_NANO-SIM-7P-H1.37/SIM-SMD_NANO-SIM-7P-H1.37.kicad_sym)<br>封裝：[SIM-SMD_NANO-SIM-7P-H1.37](parts/SIM-SMD_NANO-SIM-7P-H1.37/SIM-SMD_NANO-SIM-7P-H1.37.pretty/SIM-SMD_NANO-SIM-7P-H1.37.kicad_mod)<br>3D：[SIM-SMD_NANO-SIM-7P-H1.37.step](parts/SIM-SMD_NANO-SIM-7P-H1.37/3d/SIM-SMD_NANO-SIM-7P-H1.37.step)、[SIM-SMD_NANO-SIM-7P-H1.37.wrl](parts/SIM-SMD_NANO-SIM-7P-H1.37/3d/SIM-SMD_NANO-SIM-7P-H1.37.wrl)<br>[俯視](parts/SIM-SMD_NANO-SIM-7P-H1.37/preview/top.png) · [等角](parts/SIM-SMD_NANO-SIM-7P-H1.37/preview/iso.png) · [封裝圖](parts/SIM-SMD_NANO-SIM-7P-H1.37/preview/footprint.png) | nRF9151 行動通訊與 GNSS 通用模組<br>**符號取自 JLCEDA/EasyEDA 官方庫，僅供參考**，使用前請自行核對原廠圖紙；封裝對應 SHOU-HAN Nano-SIM 卡座（LCSC C7529384），3D 模型自製；STEP 是整理本分享包時依 WRL 幾何形狀建立。 |

3D 模型以 SolidCraft 輔助建模、KiCad 工具整理。尺寸為建模時的參考值，實際製造 PCB 前請依手上的元件或原廠規格書確認。

## 資料夾結構

~~~text
gtgrthrst-kicad-libs/
├── README.md
├── LICENSE.md                       CC BY-SA 4.0＋KiCad 豁免（整包授權）
├── LICENSE-CERN-OHL-S-2.0.txt       SCD40／TFT32／15EDGR 沿用的原授權
├── preview.png
├── library/
│   ├── GTGRTHRST.kicad_sym       整合符號庫
│   └── GTGRTHRST.pretty/         整合封裝庫
└── parts/
    └── <元件名稱>/
        ├── <元件名稱>.kicad_sym
        ├── <元件名稱>.pretty/
        ├── 3d/                   STEP、WRL
        └── preview/              3D 預覽與封裝圖
~~~

整合庫與各元件資料夾中的封裝完全相同，共用 `parts/` 裡的 3D 模型。

## KiCad 10 安裝方式

建議使用整合庫，一次加入全部元件。

1. 解壓縮整個分享包，放到固定位置，例如 Windows 的 `D:/KiCad/gtgrthrst-kicad-libs` 或 Linux 的 `/opt/gtgrthrst-kicad-libs`。請保留原有的資料夾結構。
2. 開啟 KiCad 10 主視窗，選擇 **Preferences → Configure Paths…**（偏好設定 → 設定路徑），新增路徑變數：

   | 名稱 | 路徑 |
   |---|---|
   | `GTGRTHRST_3DMODELS` | 解壓縮資料夾底下的 **`parts`** 資料夾絕對路徑 |

   例如：`D:/KiCad/gtgrthrst-kicad-libs/parts` 或 `/opt/gtgrthrst-kicad-libs/parts`。

   所有附有 3D 模型的封裝都使用統一路徑格式：`${GTGRTHRST_3DMODELS}/<元件名稱>/3d/<模型名稱>.wrl`

3. 選擇 **Preferences → Manage Symbol Libraries…**（管理符號庫），開啟 **Global Libraries**（全域庫），瀏覽並加入 `library/GTGRTHRST.kicad_sym`，格式為 KiCad。將 **Nickname**（暱稱）設為 `GTGRTHRST`。
4. 選擇 **Preferences → Manage Footprint Libraries…**（管理封裝庫），加入 `library/GTGRTHRST.pretty`，暱稱也設為 `GTGRTHRST`。符號會以 `GTGRTHRST:<封裝名稱>` 尋找預設封裝，因此暱稱必須一致。
5. 在電路圖中從 `GTGRTHRST` 庫放置符號。若 3D 檢視器沒有顯示模型，請重新啟動 KiCad，確認上述路徑變數指向 `parts`，而不是上一層資料夾或單一元件的 `3d` 資料夾。

### 只匯入單一元件

也可以只加入 `parts/<元件名稱>/<元件名稱>.kicad_sym` 和 `parts/<元件名稱>/<元件名稱>.pretty`。兩個庫的暱稱都要設為該元件的資料夾名稱，例如 `SCD40_Module`。這種方式仍需設定相同的 `GTGRTHRST_3DMODELS`。

### 隨專案一起散布

若希望專案不依賴固定的電腦路徑，可將整個分享包複製到 KiCad 專案資料夾中，並在 **Project Specific Libraries**（專案專用庫）使用以下相對路徑新增整合庫：

- 符號庫：`${KIPRJMOD}/gtgrthrst-kicad-libs/library/GTGRTHRST.kicad_sym`
- 封裝庫：`${KIPRJMOD}/gtgrthrst-kicad-libs/library/GTGRTHRST.pretty`

兩個暱稱仍設為 `GTGRTHRST`。3D 模型可在封裝編輯器中改用專案相對路徑，把每個模型路徑開頭的 `${GTGRTHRST_3DMODELS}` 改成 `${KIPRJMOD}/gtgrthrst-kicad-libs/parts`；也可以繼續使用 `GTGRTHRST_3DMODELS`，由每位使用者各自設定。

命令列渲染時，可以直接指定變數：

~~~sh
kicad-cli pcb render -D GTGRTHRST_3DMODELS=/opt/gtgrthrst-kicad-libs/parts -o render.png board.kicad_pcb
~~~

## 3D 模型單位與格式

- KiCad 讀取 **WRL（VRML）** 時，以 **0.1 英吋**為單位，也就是 1 個 WRL 單位等於 **2.54 mm**。
- SCD40 正面與背面安裝模型、TFT32_ST7789、15EDGR 原本的 WRL 以 mm 建立，部分封裝依靠縮放係數修正。這次已將這些 WRL 的座標值除以 2.54，其他 WRL 原本就已換算。因此現在所有封裝的縮放比例都統一為 1。請勿再次縮小，否則模型會太小。
- **STEP** 檔保留自身的長度單位，未做這項換算。
- 為避免同一元件重複顯示，封裝預設顯示彩色 WRL，STEP 則設為隱藏。若要改用 STEP，可在元件或封裝的 3D 模型設定中隱藏 WRL、取消隱藏 STEP。匯出 STEP 時若缺少模型，也可改用此方式。
- SCD40 的背面安裝變體只有 WRL 模型。

## 使用注意事項

### SCD40 背面安裝

`SCD40_Module_1x04_P2.54_Back` 是預先鏡像繪製的封裝，放入 PCB 後必須翻轉（KiCad 預設按鍵 **F**）到背面 **B.Cu**。感測器朝向主板，並穿過封裝內建的 11 × 11 mm 開孔；排針焊接在感測器這一側，穿過主板後從正面焊接。若要正面朝上安裝，請使用 `SCD40_Module_1x04_P2.54`。

<table>
<tr>
<td><img src="parts/SCD40_Module/preview/back_bottom.png" alt="SCD40 背面安裝，從板底觀看" width="420"></td>
<td><img src="parts/SCD40_Module/preview/back_iso.png" alt="SCD40 背面安裝斜視圖" width="420"></td>
</tr>
</table>

### TFT 與 LoRa 封裝變體

- TFT32_ST7789 一般組裝請使用 `TFT32_ST7789_Module`，其排線折向螢幕背面。`TFT32_ST7789_FPC` 只有 FPC 焊接焊盤，`TFT32_ST7789_Module_Flat` 是排線展開狀態的參考封裝。
- 兩款 E220 的 `_ComboB` 封裝供 LoRa 三選一轉接板使用，一般設計請使用不含此後綴的封裝。

## KiCad 版本適用性

本庫以 KiCad 10（10.0.8）製作與驗證：16 個符號全為 KiCad 10 格式（`version 20251024`），21 個封裝中 14 個為 KiCad 10 格式（`version 20260206`）、7 個為 KiCad 8/9 相容格式（`version 20241229`，由專案腳本產生，故 `generator` 標記與 KiCad 10 格式封裝的 `pcbnew` 不同）。KiCad 10 可以讀取全部格式；KiCad 9 或更早的版本可能無法讀取 KiCad 10 格式的符號與封裝，建議先升級到 KiCad 10 再使用。

## 授權與來源聲明

除下方特別說明者外，本庫的符號、封裝與 3D 模型以 **CC BY-SA 4.0（Creative Commons Attribution-ShareAlike 4.0 International）** 授權，全文見 [LICENSE.md](LICENSE.md)。這代表：**修改並再散布本元件庫**時，必須以相同的 CC BY-SA 4.0 授權分享；但**使用本庫設計出來的電路板**（包含電路圖、PCB 與匯出的製造檔）不需要開放授權。

這裡沿用 KiCad 官方元件庫的豁免語句，寫在授權全文之前：

> To the extent that the creation of electronic designs that use "Licensed Material" can be considered to be "Adapted Material", then the copyright holder waives article 3 of the license with respect to these designs and any generated files which use data provided as part of the "Licensed Material".

### 沿用 CERN-OHL-S-2.0 的 3 個元件

SCD40_Module、TFT32_ST7789 和 15EDGR-3.81-4P 這 3 個元件來自 [picow-scd40-tft](https://github.com/gtgrthrst/picow-scd40-tft)，沿用原專案的 **CERN-OHL-S-2.0**（強互惠硬體授權），全文見 [LICENSE-CERN-OHL-S-2.0.txt](LICENSE-CERN-OHL-S-2.0.txt)。也就是說，本庫內容由「**CC BY-SA 4.0（含 KiCad 豁免）為主＋3 個元件沿用 CERN-OHL-S-2.0**」組成，並非整包單一授權。

### SIM 卡座符號來源（重要）

`SIM-SMD_NANO-SIM-7P-H1.37` 的**電路圖符號**原取自 **JLCEDA/EasyEDA 官方元件庫**（符號 `Source` 欄位如實標註 `JLCEDA/EasyEDA Official Library, https://easyeda.com`，並加註僅供參考；本包未更動該來源標註），**僅供參考**。若要把它用進正式或商用產品，建議自行依原廠（SHOU-HAN）圖紙核對腳位與尺寸，或重新繪製一份符號。封裝與 3D 模型不在上述 JLCEDA/EasyEDA 來源範圍內。

本包**不包含 EBYTE 官方**的 3D 模型，尤其是未取得再散布授權的 E220-900T22S 官方 STEP 檔。兩款 E220 所附的是參考公開規格製作的自製模型。KiCad 標準元件及其他第三方模型也未收錄。文中的品牌與產品名稱為各權利人所有。

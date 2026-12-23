---
date: '2026-12-23'
description: 了解如何使用 Aspose.Imaging for Java 調整圖像亮度，涵蓋圖像載入、快取以及高效儲存 TIFF 檔案的方式。
keywords:
- how to adjust brightness
- load image java
- cache image java
- java image manipulation tutorial
- Aspose.Imaging for Java
lastmod: '2026-12-23'
og_description: 使用 Aspose.Imaging 調整 Java 圖像亮度的方法。了解如何載入、快取、調整亮度，並在幾個步驟內高效儲存 TIFF
  檔案。
og_image_alt: Guide showing Java code to adjust image brightness with Aspose.Imaging
og_title: 如何使用 Aspose.Imaging 在 Java 圖像中調整亮度
schemas:
- author: Aspose
  dateModified: '2026-12-23'
  description: Learn how to adjust brightness of images using Aspose.Imaging for Java,
    covering image loading, caching, and saving TIFF files efficiently.
  headline: How to Adjust Brightness with Aspose.Imaging for Java
  type: TechArticle
- questions:
  - answer: Java 8 or higher.
    question: What is the minimum JDK version required?
  - answer: Download a temporary license from the [Aspose website](https://purchase.aspose.com/temporary-license/).
    question: How can I obtain a free trial of Aspose.Imaging?
  - answer: Caching is recommended when you perform multiple operations on the same
      image; it reduces I/O overhead.
    question: Is caching necessary for every image operation?
  - answer: Yes, Aspose.Imaging also supports contrast, gamma correction, and more.
    question: Can I adjust other properties besides brightness?
  - answer: Forgetting to set `BitsPerSample` or using an unsupported `Photometric`
      value can cause runtime errors.
    question: What are typical pitfalls when saving TIFF files?
  type: FAQPage
tags:
- image processing
- Aspose.Imaging
- Java brightness adjustment
- TIFF conversion
title: 如何使用 Aspose.Imaging for Java 調整亮度
url: /zh-hant/java/color-brightness-adjustments/aspose-imaging-java-image-brightness-guide/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.Imaging for Java 調整亮度

## 簡介

如果您需要在 Java 應用程式中 **調整亮度** 圖片，本指南將精確說明操作步驟。無論您是在建構照片編輯工具、批次處理管線，或自動標記系統，掌握影像載入、快取與 TIFF 匯出都能讓程式碼更快、更可靠。Aspose.Imaging for Java 支援 **150+ image formats**，且能在記憶體使用低於 200 MB 的情況下處理多百萬像素檔案，為您提供彈性與效能。

**您將學習**

- 如何設定 Aspose.Imaging for Java。  
- **如何載入影像** 從磁碟或資源。  
- 如何 **快取影像** 使用 `RasterImage` 以獲得最佳速度。  
- 如何 **調整亮度** 光柵影像。  
- **如何儲存 TIFF** 檔案並使用自訂選項。

## 快速答案
- **載入影像的主要類別是什麼？** `Image.load()` 來自 Aspose.Imaging 函式庫。  
- **哪個方法可變更亮度？** `RasterImage.adjustBrightness(int value)`。  
- **我需要快取影像嗎？** 快取可在對同一影像執行多個操作時提升效能。  
- **我可以將結果儲存為 TIFF 嗎？** 可以，使用 `TiffOptions` 搭配 `rasterImage.save()`。  
- **需要哪個 Java 版本？** Java 8 或更高版本。

## 什麼是影像亮度調整？

影像亮度調整透過對每個像素的色彩值加上一個統一的偏移量來改變其強度。正值會使整張圖片變亮，負值則變暗，且不會改變色相或飽和度，保持原始色彩平衡。

## 為何使用 Aspose.Imaging for Java？

Aspose.Imaging 在一般伺服器上可於 2 秒內處理 **高達 4000 × 4000 像素** 的影像，並支援 **150+ 輸入與輸出格式**，包括 TIFF、PNG、JPEG 與 WebP。其內建快取機制在同一影像進行多次編輯時，可減少高達 **70 %** 的 I/O。

## 先決條件

- 基本的 Java 知識（物件導向概念）。  
- 已安裝 JDK 8 或更新版本。  
- IDE，例如 IntelliJ IDEA 或 Eclipse。  
- Maven 或 Gradle 用於相依性管理。

## 設定 Aspose.Imaging for Java

### Maven 整合

將以下相依性加入您的 `pom.xml` 檔案：

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-imaging</artifactId>
    <version>25.5</version>
</dependency>
```

### Gradle 整合

在您的 `build.gradle` 檔案中加入：

```gradle
compile(group: 'com.aspose', name: 'aspose-imaging', version: '25.5')
```

### 直接下載

如果您偏好手動方式，請從 [Aspose.Imaging for Java releases](https://releases.aspose.com/imaging/java/) 下載最新的 JAR。

#### 授權取得

您可以先下載臨時授權以免費試用，或在需要時購買完整授權。請前往 [purchase page](https://purchase.aspose.com/buy) 取得授權，並依照網站上的說明進行設定。更多資訊請參閱 [Aspose website](https://purchase.aspose.com/temporary-license/)。

## 實作指南

以下是一個 **Java 影像處理教學**，逐步說明每個步驟。程式碼區塊保持原樣，以確保相容性。

### 載入影像

載入影像通常是任何影像處理管線的第一步。

#### 步驟 1：匯入必要的函式庫
```java
import com.aspose.imaging.Image;
```

#### 步驟 2：定義目錄路徑
設定影像檔案所在的目錄：

```java
String YOUR_DOCUMENT_DIRECTORY = "YOUR_DOCUMENT_DIRECTORY/aspose-logo.jpg";
```

#### 步驟 3：載入影像
`Image.load()` 會將影像檔案載入記憶體，並回傳代表光柵資料的 `Image` 物件。

```java
Image loadImage() {
    return Image.load(YOUR_DOCUMENT_DIRECTORY);
}
```

## 轉型與快取 RasterImage

快取可顯著提升效能，尤其在需要對同一影像執行多項操作時。

#### 定義說明
`RasterImage` 是 Aspose.Imaging 用於像素層級操作的核心類別，提供直接存取位圖資料的能力，並支援記憶體內快取。

#### 步驟 1：匯入必要的函式庫
```java
import com.aspose.imaging.RasterImage;
```

#### 步驟 2：將影像處理為 RasterImage
```java
void processRasterImage(Image image) {
    if (image instanceof RasterImage) {
        try (RasterImage rasterImage = (RasterImage) image) {
            if (!rasterImage.isCached()) {
                rasterImage.cacheData();
            }
        }
    }
}
```

## 調整影像亮度

現在影像已快取，您可以安全地調整其亮度。

#### 定義說明
`RasterImage.adjustBrightness(int value)` 會依提供的整數（‑255 至 255）調整每個像素的亮度，正值使影像變亮，負值使影像變暗。

#### 步驟 1：匯入必要的函式庫
```java
import com.aspose.imaging.RasterImage;
```

#### 步驟 2：調整 RasterImage 的亮度
```java
void adjustBrightness(RasterImage rasterImage) {
    // Increase or decrease brightness by a value (e.g., 70)
    rasterImage.adjustBrightness(70);
}
```

## 將影像儲存為 TIFF

最後，您將學習 **如何儲存 TIFF** 檔案並設定所需的參數。

#### 定義說明
`TiffOptions` 用於設定 TIFF 輸出的壓縮、每樣本位元數與光度設定，確保與下游工具的相容性。

#### 步驟 1：匯入必要的函式庫
```java
import com.aspose.imaging.fileformats.tiff.enums.TiffExpectedFormat;
import com.aspose.imaging.fileformats.tiff.enums.TiffPhotometrics;
import com.aspose.imaging.imageoptions.TiffOptions;
```

#### 步驟 2：設定 TIFF 選項並儲存影像
```java
void saveAsTiff(RasterImage rasterImage) {
    TiffOptions tiffOptions = new TiffOptions(TiffExpectedFormat.Default);
    tiffOptions.setBitsPerSample(new int[]{8, 8, 8});
    tiffOptions.setPhotometric(TiffPhotometrics.Rgb);

    String YOUR_OUTPUT_DIRECTORY = "YOUR_OUTPUT_DIRECTORY/AdjustBrightness_out.tiff";
    rasterImage.save(YOUR_OUTPUT_DIRECTORY, tiffOptions);
}
```

## 如何在 Java 影像中使用 Aspose.Imaging 調整亮度？

要調整亮度，首先使用 `Image.load()` 載入來源檔案，然後將取得的 `Image` 轉型為 `RasterImage`。在光柵上呼叫 `adjustBrightness(int value)`，其中值範圍為 –255（最暗）至 255（最亮）。最後，使用 `TiffOptions` 或其他您選擇的格式儲存修改後的光柵。

## 常見問題與解決方案

| 問題 | 解決方案 |
|------|----------|
| 大檔案出現 `OutOfMemoryError` | 啟用快取 (`rasterImage.cacheData()`) 並以較小的區塊處理。 |
| 亮度變化未顯示 | 確認調整值在允許範圍內（‑255 至 255）。 |
| TIFF 儲存失敗 | 檢查 `TiffOptions` 設定，特別是 `BitsPerSample` 與 `Photometric`。 |

## 常見問答

**Q: 最低需要的 JDK 版本是什麼？**  
A: Java 8 或更高版本。

**Q: 如何取得 Aspose.Imaging 的免費試用？**  
A: 從 [Aspose website](https://purchase.aspose.com/temporary-license/) 下載臨時授權。

**Q: 快取是否每次影像操作都必須？**  
A: 當對同一影像執行多個操作時建議使用快取，可減少 I/O 開銷。

**Q: 除了亮度，我可以調整其他屬性嗎？**  
A: 可以，Aspose.Imaging 亦支援對比度、伽瑪校正等功能。

**Q: 儲存 TIFF 檔案時常見的陷阱是什麼？**  
A: 忘記設定 `BitsPerSample` 或使用不支援的 `Photometric` 會導致執行時錯誤。

## 資源

- [Aspose.Imaging 文件](https://reference.aspose.com/imaging/java/)
- [下載 Aspose.Imaging for Java](https://releases.aspose.com/imaging/java/)
- [購買授權](https://purchase.aspose.com/buy)
- [免費試用方案](https://releases.aspose.com/imaging/java/)
- [臨時授權資訊](https://purchase.aspose.com/temporary-license/)
- [Aspose 支援論壇](https://forum.aspose.com/c/imaging/14)

---

**最後更新：** 2026-12-23  
**測試環境：** Aspose.Imaging 25.5 for Java  
**作者：** Aspose

## 相關教學

- [在 Java 中使用 Aspose.Imaging 高效載入與儲存 TIFF 影像](/imaging/java/image-loading-saving/aspose-imaging-java-tiff-image-saving/)
- [Java 影像處理與 Aspose.Imaging：載入、增強與儲存影像](/imaging/java/image-loading-saving/java-image-processing-aspose-imaging-load-adjust-save/)
- [Java 影像處理與 Aspose.Imaging：載入、快取與裁切](/imaging/java/getting-started/java-image-processing-aspose-imaging-load-cache-crop/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
---
date: '2026-12-12'
description: 了解如何在 Java 中旋轉 TIFF 頁面，並使用 Aspose.Imaging 以批次方式匯出。一步一步的指南，涵蓋環境設定、頁面旋轉、記憶體效能處理，以及最佳實踐。
keywords:
- rotate tiff pages java
- batch tiff processing java
- Aspose.Imaging Java
- multi‑page TIFF export
lastmod: '2026-12-12'
og_description: 了解如何在 Java 中旋轉 TIFF 頁面，並使用 Aspose.Imaging 以批次方式匯出。一步一步的指南，涵蓋環境設定、頁面旋轉、記憶體效能處理，以及最佳實踐。
og_image_alt: 'Developer guide: rotate TIFF pages in Java using Aspose.Imaging'
og_title: 如何在 Java 中旋轉 TIFF 頁面並使用 Aspose 匯出
schemas:
- author: Aspose
  dateModified: '2026-12-12'
  description: Learn how to rotate TIFF pages in Java and export them in batch using
    Aspose.Imaging. Step‑by‑step guide covering setup, page rotation, memory‑efficient
    processing, and best practices.
  headline: How to rotate TIFF pages in Java and export with Aspose
  type: TechArticle
- description: Learn how to rotate TIFF pages in Java and export them in batch using
    Aspose.Imaging. Step‑by‑step guide covering setup, page rotation, memory‑efficient
    processing, and best practices.
  name: How to rotate TIFF pages in Java and export with Aspose
  steps:
  - name: load the source TIFF file
    text: Define the input and output directories, then point Aspose.Imaging to the
      file you want to process.
  - name: set up a page‑exporting action (tiff file rotation)
    text: PageExportingAction is an Aspose.Imaging class that lets you run custom
      code for each page during export. Create a `PageExportingAction` that rotates
      each page by 90 degrees. The action runs for every page in the multi‑page TIFF.
  - name: run and verify
    text: Execute the program. After it finishes, you’ll find `ExportTiffBatchMode_output.tif`
      in your output folder, with every page rotated as specified.
  type: HowTo
- questions:
  - answer: Increase the JVM heap size (`-Xmx2G` or more) and rely on the `PageExportingAction`
      to process pages one at a time, which keeps memory usage low.
    question: How do I handle very large TIFF files?
  - answer: Yes, it supports JPEG, PNG, BMP, GIF, and many more. See the full list
      in the [documentation](https://reference.aspose.com/imaging/java/).
    question: Can Aspose.Imaging process other image formats?
  - answer: Aspose.Imaging does not provide internal threading, but you can orchestrate
      parallel processing with Java’s `ExecutorService` or parallel streams.
    question: Is there built‑in multi‑threading for batch processing?
  - answer: The trial version adds watermarks and is time‑limited. For unrestricted
      use, obtain a temporary or full license.
    question: What are the limitations of the free trial?
  - answer: Visit the [support forum](https://forum.aspose.com/c/imaging/14) for community
      assistance and official Aspose support.
    question: Where can I get help if I run into issues?
  type: FAQPage
tags:
- rotate TIFF
- Aspose.Imaging
- Java image processing
- batch export
title: 如何在 Java 中旋轉 TIFF 頁面並使用 Aspose 匯出
url: /zh-hant/java/batch-processing-multi-threading/batch-process-export-tiff-aspose-imaging-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中旋轉 TIFF 頁面並使用 Aspose 匯出

### 簡介

如果您需要在 Java 中 **旋轉 TIFF 頁面** 並高效匯出結果，特別是處理多頁文件時，本教學適合您。我們將示範一個實際範例，載入 TIFF、旋轉每一頁，並儲存為新檔案——同時保持低記憶體使用量。最後您將了解為何 Aspose.Imaging 是 Java 專案中高效能影像處理的首選。

**您將學習**
- 將 Aspose.Imaging 加入 Java 專案。  
- 使用 **PageExportingAction** 來處理 **multi‑page TIFF** 檔案。  
- 自動將每頁旋轉 90°。  
- 匯出批次處理的 TIFF 而不耗盡 JVM 堆積。

## 快速解答
`TiffImage` 類別代表多頁 TIFF 影像，並提供載入、編輯與儲存頁面的方式。

- **處理 TIFF 的主要類別是什麼？** `TiffImage` 來自 Aspose.Imaging。  
- **如何旋轉每一頁？** 實作 `PageExportingAction`，並在頁面上呼叫 `rotate(90)`。  
- **是否需要授權？** 授權會移除浮水印並解鎖全部功能。  
- **可以處理大型檔案嗎？** 可以——使用 try‑with‑resources 並視需要呼叫 `System.gc()` 釋放記憶體。  
- **是否支援多執行緒？** Aspose.Imaging 本身未直接支援，但您可以使用 Java 並發工具在檔案層級平行處理。

## 如何在 Java 中旋轉 TIFF 頁面？
載入來源 TIFF 檔案，設定一個在匯出時會將每頁旋轉 90° 的 page‑exporting action，然後將修改後的影像儲存為新 TIFF。此工作流程分為兩個明確步驟——載入與處理——使程式碼保持簡潔易懂，同時函式庫透過串流處理以降低記憶體使用量。

### 步驟 1：載入來源 TIFF 檔案
定義輸入與輸出目錄，然後讓 Aspose.Imaging 指向您要處理的檔案。

```java
String dataDir = "YOUR_DOCUMENT_DIRECTORY";
String fileName = "10MB_Tif.tif";
String inputFileName = Path.combine(dataDir, fileName);
```

### 步驟 2：設定 page‑exporting action（TIFF 檔案旋轉）
PageExportingAction 是 Aspose.Imaging 的類別，可讓您在匯出時為每頁執行自訂程式碼。建立一個將每頁旋轉 90 度的 `PageExportingAction`。此動作會對多頁 TIFF 的每一頁執行。

```java
try (TiffImage tiffImage = (TiffImage) Image.load(inputFileName)) {
    tiffImage.setPageExportingAction(new PageExportingAction() {
        @Override
        public void invoke(int pageIndex, Image page) {
            System.gc(); // Manage memory usage efficiently.
            ((RasterImage) page).rotate(90); // Rotate each page by 90 degrees.
        }
    });

    String outputFileNameTif = Path.combine("YOUR_OUTPUT_DIRECTORY", "ExportTiffBatchMode_output.tif");
    tiffImage.save(outputFileNameTif); // Save the processed image.
}
```

#### 為何這很重要
- **PageExportingAction** 提供對每頁的細緻控制，適用於多頁 TIFF 情境。  
- 明確呼叫 `System.gc()` 有助於在處理極大型檔案時保持低記憶體使用。

### 步驟 3：執行並驗證
執行程式。完成後，您會在輸出資料夾中看到 `ExportTiffBatchMode_output.tif`，其中每頁皆已依指定方式旋轉。

## 什麼是 Aspose.Imaging for Java？

Aspose.Imaging for Java 是一套完整的影像處理函式庫，支援 **100 多種影像格式**，包括多頁 TIFF、JPEG、PNG、BMP 與 GIF。憑藉其串流處理引擎，它可在不將整個文件載入記憶體的情況下處理最多 **500 頁** 的 TIFF 檔案。

## 為何在批次 TIFF 處理中使用 Aspose.Imaging？
- **完整格式支援** – 處理多頁 TIFF、JPEG、PNG、BMP 等多種格式。  
- **記憶體效能佳** – 串流載入與逐頁處理降低堆積壓力；一個 300 頁的 TIFF 只佔用不到 150 MB 記憶體。  
- **豐富 API** – 內建如 `PageExportingAction` 等動作，讓您在不撰寫樣板程式碼的情況下注入自訂邏輯。

## 前置條件
- **Aspose.Imaging for Java**（可透過 Maven、Gradle 或直接下載取得）。  
- 已安裝並設定 **JDK 8+**。  
- 具備 Java 語法與專案建置工具的基本知識。

## 設定 Aspose.Imaging for Java

以下是將函式庫加入專案的三種支援方式。

### Maven
在您的 `pom.xml` 檔案中加入以下相依性：

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-imaging</artifactId>
    <version>25.5</version>
</dependency>
```

### Gradle
在您的 `build.gradle` 檔案中加入此行：

```gradle
compile(group: 'com.aspose', name: 'aspose-imaging', version: '25.5')
```

### 直接下載
您也可以從 [Aspose.Imaging for Java releases](https://releases.aspose.com/imaging/java/) 取得最新的 JAR。

#### 取得授權
若要解鎖全部功能，請取得授權：
- **免費試用** – 短期內無限制探索。  
- **臨時授權** – 適合短期專案。  
- **正式購買** – 建議於正式環境使用。

#### 基本初始化
在應用程式啟動時載入授權：

```java
// Load the license if available
License license = new License();
license.setLicense("path_to_your_license_file.lic");
```

## 自訂頁面匯出動作
如果需要更進階的處理（例如套用濾鏡、變更解析度），可繼承 `PageExportingAction` 類別並加入自訂邏輯。此彈性使解決方案能在複雜的流程中具備可擴充性。

## 實務應用

| 情境 | 批次匯出如何協助 |
|------|-------------------|
| **醫學影像** | 旋轉並匯出多頁 DICOM 衍生的 TIFF，以供後續分析。 |
| **檔案保存** | 將大量掃描文件集合轉換為方向一致的 TIFF。 |
| **印刷服務** | 為大型印表機準備高解析度 TIFF，確保頁面方向正確。 |

## 效能考量
- **垃圾回收** – 僅在必要時呼叫 `System.gc()`；過度使用會降低效能。  
- **資源管理** – try‑with‑resources 區塊可確保檔案句柄即時釋放。  
- **JVM 堆積** – 處理極大型檔案時，請增大堆積大小（`-Xmx2G` 或更高）以避免 `OutOfMemoryError`。

## 結論
您現在已掌握完整且可投入生產環境的 **在 Java 中旋轉 TIFF 頁面** 並使用 Aspose.Imaging 批次匯出的方法。此方式記憶體效能佳、易於擴充，且適用於各行各業。

### 後續步驟
- 嘗試其他頁面操作（例如縮放、顏色轉換）。  
- 將此流程與 Java 的 `ExecutorService` 結合，以平行處理多個 TIFF 檔案。  
- 探索 Aspose.Imaging 的其他功能，如中繼資料編輯或格式轉換。

## 常見問答

**Q: 如何處理極大型的 TIFF 檔案？**  
A: 增加 JVM 堆積大小（`-Xmx2G` 或更高），並依賴 `PageExportingAction` 逐頁處理，以保持低記憶體使用。

**Q: Aspose.Imaging 能處理其他影像格式嗎？**  
A: 可以，它支援 JPEG、PNG、BMP、GIF 等多種格式。完整列表請參閱 [documentation](https://reference.aspose.com/imaging/java/)。

**Q: 是否內建多執行緒以支援批次處理？**  
A: Aspose.Imaging 未提供內部執行緒支援，但您可使用 Java 的 `ExecutorService` 或平行串流自行安排平行處理。

**Q: 免費試用版有哪些限制？**  
A: 試用版會加上浮水印且有時間限制。若需無限制使用，請取得臨時或正式授權。

**Q: 若遇到問題，該向何處尋求協助？**  
A: 請前往 [support forum](https://forum.aspose.com/c/imaging/14) 取得社群協助與官方支援。

## 資源
- **Documentation**: 詳細指南與 API 參考位於 [Aspose.Imaging for Java documentation](https://reference.aspose.com/imaging/java/)
- **Download**: 最新發行版可於 [Aspose.Imaging for Java downloads](https://releases.aspose.com/imaging/java/) 取得
- **Purchase**: 透過 [Aspose's purchase page](https://purchase.aspose.com/buy) 購買授權
- **Free trial**: 使用 [free trial version](https://releases.aspose.com/imaging/java/) 開始探索功能
- **Temporary license**: 於 [Aspose's temporary license page](https://purchase.aspose.com/temporary-license/) 申請臨時授權
- **Support**: 如有任何問題，請前往 [support forum](https://forum.aspose.com/c/imaging/14)

---

**最後更新：** 2026-12-12  
**測試環境：** Aspose.Imaging 25.5 for Java  
**作者：** Aspose

## 相關教學

- [使用 Aspose.Imaging 處理 Java 多頁 TIFF](/imaging/java/image-conversion-and-optimization/raster-image-frame-saving/)
- [使用 Aspose.Imaging for Java 分割多頁 TIFF 影格](/imaging/java/image-conversion-and-optimization/tiff-image-frame-splitting/)
- [使用 Aspose.Imaging 在 Java 中高效處理 TIFF 影格](/imaging/java/format-specific-operations/master-tiff-frame-processing-aspose-imaging-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
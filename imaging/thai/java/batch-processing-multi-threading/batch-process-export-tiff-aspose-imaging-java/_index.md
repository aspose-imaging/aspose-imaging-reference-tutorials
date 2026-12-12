---
date: '2026-12-12'
description: เรียนรู้วิธีหมุนหน้ากระดาษ TIFF ใน Java และส่งออกเป็นชุดโดยใช้ Aspose.Imaging
  คู่มือแบบขั้นตอนที่ครอบคลุม setup, page rotation, memory‑efficient processing, และ
  best practices.
keywords:
- rotate tiff pages java
- batch tiff processing java
- Aspose.Imaging Java
- multi‑page TIFF export
lastmod: '2026-12-12'
og_description: เรียนรู้วิธีหมุนหน้ากระดาษ TIFF ใน Java และส่งออกเป็นชุดโดยใช้ Aspose.Imaging
  คู่มือแบบขั้นตอนที่ครอบคลุม setup, page rotation, memory‑efficient processing, และ
  best practices.
og_image_alt: 'Developer guide: rotate TIFF pages in Java using Aspose.Imaging'
og_title: วิธีหมุนหน้ากระดาษ TIFF ใน Java และส่งออกด้วย Aspose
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
title: วิธีหมุนหน้ากระดาษ TIFF ใน Java และส่งออกด้วย Aspose
url: /th/java/batch-processing-multi-threading/batch-process-export-tiff-aspose-imaging-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีหมุนหน้า TIFF ใน Java และส่งออกด้วย Aspose

### บทนำ

หากคุณต้องการ **หมุนหน้า TIFF ใน Java** และส่งออกผลลัพธ์อย่างมีประสิทธิภาพ, โดยเฉพาะเมื่อทำงานกับเอกสารหลายหน้า, บทแนะนำนี้เหมาะสำหรับคุณ เราจะเดินผ่านตัวอย่างจริงที่โหลด TIFF, หมุนแต่ละหน้า, และบันทึกไฟล์ใหม่—ทั้งหมดนี้โดยคงการใช้หน่วยความจำน้อยที่สุด เมื่อเสร็จแล้วคุณจะเห็นว่า Aspose.Imaging เป็นตัวเลือกอันดับต้น ๆ สำหรับการจัดการภาพที่มีประสิทธิภาพสูงในโครงการ Java

**สิ่งที่คุณจะได้เรียนรู้**
- เพิ่ม Aspose.Imaging ไปยังโครงการ Java.  
- ใช้ **PageExportingAction** เพื่อประมวลผลไฟล์ **multi‑page TIFF**.  
- หมุนทุกหน้าโดยอัตโนมัติ 90°.  
- ส่งออก TIFF ที่ประมวลผลเป็นชุดโดยไม่ทำให้ heap ของ JVM หมด.

## คำตอบอย่างรวดเร็ว
คลาส `TiffImage` แทนภาพ TIFF แบบหลายหน้าและให้เมธอดสำหรับการโหลด, แก้ไข, และบันทึกหน้า.

- **คลาสหลักสำหรับการจัดการ TIFF คืออะไร?** `TiffImage` จาก Aspose.Imaging.  
- **ฉันจะหมุนแต่ละหน้าด้วยวิธีใด?** สร้าง `PageExportingAction` และเรียก `rotate(90)` บนหน้า.  
- **ฉันต้องการไลเซนส์หรือไม่?** ไลเซนส์จะลบลายน้ำและเปิดใช้งานฟังก์ชันเต็ม.  
- **ฉันสามารถประมวลผลไฟล์ขนาดใหญ่ได้หรือไม่?** ใช่ — ใช้ try‑with‑resources และเรียก `System.gc()` ตามต้องการเพื่อคืนหน่วยความจำ.  
- **การทำงานหลายเธรดสนับสนุนหรือไม่?** ไม่โดยตรงใน Aspose.Imaging แต่คุณสามารถทำงานแบบขนานระดับไฟล์ด้วยยูทิลิตี้การทำงานพร้อมกันของ Java.

## วิธีหมุนหน้า TIFF ใน Java?
โหลดไฟล์ TIFF ต้นฉบับ, ตั้งค่า page‑exporting action ที่หมุนแต่ละหน้าโดย 90°, แล้วบันทึกภาพที่แก้ไขเป็น TIFF ใหม่ กระบวนการนี้แบ่งเป็นสองขั้นตอนชัดเจน — การโหลดและการประมวลผล — เพื่อให้โค้ดกระชับและเข้าใจง่าย ในขณะที่ไลบรารีจัดการสตรีมเพื่อคงการใช้หน่วยความจำให้น้อยที่สุด

### ขั้นตอนที่ 1: โหลดไฟล์ TIFF ต้นฉบับ
กำหนดไดเรกทอรีอินพุตและเอาต์พุต, จากนั้นชี้ Aspose.Imaging ไปยังไฟล์ที่ต้องการประมวลผล.

```java
String dataDir = "YOUR_DOCUMENT_DIRECTORY";
String fileName = "10MB_Tif.tif";
String inputFileName = Path.combine(dataDir, fileName);
```

### ขั้นตอนที่ 2: ตั้งค่า page‑exporting action (การหมุนไฟล์ tiff)
PageExportingAction เป็นคลาสของ Aspose.Imaging ที่ให้คุณรันโค้ดกำหนดเองสำหรับแต่ละหน้าในระหว่างการส่งออก สร้าง `PageExportingAction` ที่หมุนแต่ละหน้าโดย 90 องศา การกระทำนี้จะทำงานสำหรับทุกหน้าใน TIFF แบบหลายหน้า.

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

#### ทำไมเรื่องนี้ถึงสำคัญ
- **PageExportingAction** ให้การควบคุมละเอียดต่อแต่ละหน้า, เหมาะสำหรับสถานการณ์ TIFF แบบหลายหน้า.  
- การเรียก `System.gc()` อย่างชัดเจนช่วยลดการใช้หน่วยความจำเมื่อประมวลผลไฟล์ขนาดใหญ่มาก.

### ขั้นตอนที่ 3: รันและตรวจสอบ
เรียกใช้โปรแกรม หลังจากเสร็จสิ้น คุณจะพบไฟล์ `ExportTiffBatchMode_output.tif` ในโฟลเดอร์เอาต์พุต, โดยทุกหน้าถูกหมุนตามที่ระบุ.

## Aspose.Imaging สำหรับ Java คืออะไร?
Aspose.Imaging สำหรับ Java เป็นไลบรารีการประมวลผลภาพที่ครอบคลุม รองรับ **รูปแบบภาพกว่า 100 ประเภท**, รวมถึง multi‑page TIFF, JPEG, PNG, BMP, และ GIF สามารถจัดการไฟล์ TIFF ที่มีได้ถึง **500 หน้า** โดยไม่ต้องโหลดเอกสารทั้งหมดเข้าสู่หน่วยความจำ, ขอบคุณเครื่องมือประมวลผลแบบสตรีมของมัน.

## ทำไมต้องใช้ Aspose.Imaging สำหรับการประมวลผล TIFF เป็นชุด?
- **รองรับรูปแบบเต็ม** – จัดการ multi‑page TIFF, JPEG, PNG, BMP, และอื่น ๆ.  
- **ประหยัดหน่วยความจำ** – การโหลดแบบสตรีมและการประมวลผลหน้า‑ต่อหน้า ลดความกดดันของ heap; TIFF 300 หน้าใช้ RAM น้อยกว่า 150 MB.  
- **API ครบ** – แอคชันในตัวเช่น `PageExportingAction` ให้คุณแทรกตรรกะแบบกำหนดเองโดยไม่ต้องเขียนโค้ดซ้ำซ้อน.

## ข้อกำหนดเบื้องต้น
- **Aspose.Imaging สำหรับ Java** (สามารถดาวน์โหลดได้ผ่าน Maven, Gradle, หรือดาวน์โหลดโดยตรง).  
- **JDK 8+** ที่ติดตั้งและกำหนดค่าแล้ว.  
- ความคุ้นเคยพื้นฐานกับไวยากรณ์ Java และเครื่องมือสร้างโปรเจกต์.

## การตั้งค่า Aspose.Imaging สำหรับ Java
ด้านล่างเป็นสามวิธีที่รองรับในการเพิ่มไลบรารีลงในโปรเจกต์ของคุณ.

### Maven
เพิ่ม dependency ต่อไปนี้ในไฟล์ `pom.xml` ของคุณ:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-imaging</artifactId>
    <version>25.5</version>
</dependency>
```

### Gradle
ใส่บรรทัดนี้ในไฟล์ `build.gradle` ของคุณ:

```gradle
compile(group: 'com.aspose', name: 'aspose-imaging', version: '25.5')
```

### ดาวน์โหลดโดยตรง
คุณสามารถดาวน์โหลด JAR ล่าสุดจาก [Aspose.Imaging for Java releases](https://releases.aspose.com/imaging/java/).

#### การรับไลเซนส์
เพื่อเปิดใช้งานคุณสมบัติทั้งหมด, ขอรับไลเซนส์:
- **ทดลองใช้ฟรี** – สำรวจโดยไม่มีข้อจำกัดในช่วงเวลาสั้น.  
- **ไลเซนส์ชั่วคราว** – เหมาะสำหรับโครงการระยะสั้น.  
- **ซื้อเต็มรูปแบบ** – แนะนำสำหรับการใช้งานในสภาพแวดล้อมการผลิต.

#### การเริ่มต้นพื้นฐาน
โหลดไลเซนส์ของคุณเมื่อแอปพลิเคชันเริ่มทำงาน:

```java
// Load the license if available
License license = new License();
license.setLicense("path_to_your_license_file.lic");
```

## การกระทำการส่งออกหน้าที่กำหนดเอง
หากคุณต้องการการประมวลผลที่ซับซ้อนมากขึ้น (เช่น การใช้ฟิลเตอร์, การเปลี่ยนความละเอียด), ให้ขยายคลาส `PageExportingAction` ด้วยตรรกะของคุณเอง ความยืดหยุ่นนี้ทำให้โซลูชันสามารถขยายได้สำหรับ pipeline ที่ซับซ้อน.

## การประยุกต์ใช้งานจริง

| สถานการณ์ | วิธีที่การส่งออกเป็นชุดช่วยได้ |
|----------|----------------------------|
| **การแพทย์ภาพ** | หมุนและส่งออก TIFF ที่ได้จาก DICOM แบบหลายหน้าเพื่อการวิเคราะห์ต่อเนื่อง. |
| **การเก็บถาวร** | แปลงคอลเลกชันเอกสารสแกนขนาดใหญ่ให้เป็น TIFF ที่มีการจัดแนวเดียวกัน. |
| **บริการพิมพ์** | เตรียม TIFF ความละเอียดสูงสำหรับเครื่องพิมพ์ขนาดใหญ่โดยมั่นใจว่าการจัดแนวหน้าถูกต้อง. |

## ข้อพิจารณาด้านประสิทธิภาพ
- **การเก็บกาก** – เรียก `System.gc()` เฉพาะเมื่อจำเป็น; การใช้มากเกินไปอาจทำให้ประสิทธิภาพลดลง.  
- **การจัดการทรัพยากร** – บล็อก try‑with‑resources รับประกันว่าการจัดการไฟล์จะถูกปล่อยอย่างทันท่วงที.  
- **JVM heap** – สำหรับไฟล์ขนาดใหญ่มาก, เพิ่มขนาด heap (`-Xmx2G` หรือมากกว่า) เพื่อหลีกเลี่ยง `OutOfMemoryError`.

## สรุป
ตอนนี้คุณมีวิธีที่สมบูรณ์พร้อมใช้งานสำหรับ **การหมุนหน้า TIFF ใน Java** และส่งออกเป็นชุดโดยใช้ Aspose.Imaging. วิธีนี้ประหยัดหน่วยความจำ, ง่ายต่อการขยาย, และเหมาะกับอุตสาหกรรมหลากหลาย.

### ขั้นตอนต่อไป
- ทดลองกับการดำเนินการหน้าต่างอื่น (เช่น การสเกล, การแปลงสี).  
- ผสานวิธีการนี้กับ `ExecutorService` ของ Java เพื่อประมวลผลหลายไฟล์ TIFF พร้อมกัน.  
- สำรวจความสามารถเพิ่มเติมของ Aspose.Imaging เช่น การแก้ไขเมตาดาต้า หรือการแปลงรูปแบบ.

## คำถามที่พบบ่อย

**ถาม: ฉันจะจัดการไฟล์ TIFF ขนาดใหญ่มากได้อย่างไร?**  
ตอบ: เพิ่มขนาด heap ของ JVM (`-Xmx2G` หรือมากกว่า) และใช้ `PageExportingAction` เพื่อประมวลผลหน้าแบบทีละหน้า, ซึ่งช่วยลดการใช้หน่วยความจำ.

**ถาม: Aspose.Imaging สามารถประมวลผลรูปแบบภาพอื่นได้หรือไม่?**  
ตอบ: ใช่, รองรับ JPEG, PNG, BMP, GIF, และอื่น ๆ ดูรายการเต็มใน [documentation](https://reference.aspose.com/imaging/java/).

**ถาม: มีการทำงานหลายเธรดในตัวสำหรับการประมวลผลเป็นชุดหรือไม่?**  
ตอบ: Aspose.Imaging ไม่ได้ให้การทำงานหลายเธรดในตัว, แต่คุณสามารถจัดการการทำงานขนานด้วย `ExecutorService` หรือ parallel streams ของ Java.

**ถาม: ข้อจำกัดของการทดลองใช้ฟรีคืออะไร?**  
ตอบ: เวอร์ชันทดลองจะเพิ่มลายน้ำและมีระยะเวลาจำกัด. เพื่อการใช้งานไม่จำกัด, ขอรับไลเซนส์ชั่วคราวหรือเต็มรูปแบบ.

**ถาม: ฉันจะหาความช่วยเหลือได้จากที่ไหนหากพบปัญหา?**  
ตอบ: เยี่ยมชม [support forum](https://forum.aspose.com/c/imaging/14) เพื่อรับความช่วยเหลือจากชุมชนและทีมสนับสนุนของ Aspose.

## แหล่งข้อมูล

- **Documentation**: คู่มือและอ้างอิง API ที่ละเอียดที่ [Aspose.Imaging for Java documentation](https://reference.aspose.com/imaging/java/)
- **Download**: รุ่นล่าสุดที่ [Aspose.Imaging for Java downloads](https://releases.aspose.com/imaging/java/)
- **Purchase**: ซื้อไลเซนส์ผ่าน [Aspose's purchase page](https://purchase.aspose.com/buy)
- **Free trial**: เริ่มสำรวจคุณสมบัติกับ [free trial version](https://releases.aspose.com/imaging/java/)
- **Temporary license**: ขอไลเซนส์ชั่วคราวผ่าน [Aspose's temporary license page](https://purchase.aspose.com/temporary-license/)
- **Support**: สำหรับคำถามใด ๆ, เยี่ยมชม [support forum](https://forum.aspose.com/c/imaging/14)

**อัปเดตล่าสุด:** 2026-12-12  
**ทดสอบด้วย:** Aspose.Imaging 25.5 for Java  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [ประมวลผล multi-page tiff java ด้วย Aspose.Imaging](/imaging/java/image-conversion-and-optimization/raster-image-frame-saving/)
- [แยกเฟรม Multi Page TIFF ด้วย Aspose.Imaging สำหรับ Java](/imaging/java/image-conversion-and-optimization/tiff-image-frame-splitting/)
- [การประมวลผลเฟรม TIFF อย่างมีประสิทธิภาพใน Java ด้วย Aspose.Imaging](/imaging/java/format-specific-operations/master-tiff-frame-processing-aspose-imaging-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
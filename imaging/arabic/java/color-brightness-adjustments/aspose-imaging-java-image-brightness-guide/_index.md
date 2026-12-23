---
date: '2026-12-23'
description: تعلم كيفية ضبط سطوع الصور باستخدام Aspose.Imaging لـ Java، مع تغطية تحميل
  الصور، التخزين المؤقت، وحفظ ملفات TIFF بكفاءة.
keywords:
- how to adjust brightness
- load image java
- cache image java
- java image manipulation tutorial
- Aspose.Imaging for Java
lastmod: '2026-12-23'
og_description: كيفية ضبط السطوع في صور Java باستخدام Aspose.Imaging. تعلم كيفية تحميل
  الصور، التخزين المؤقت، تعديل السطوع، وحفظ ملفات TIFF بكفاءة في بضع خطوات فقط.
og_image_alt: Guide showing Java code to adjust image brightness with Aspose.Imaging
og_title: كيفية ضبط السطوع في صور Java باستخدام Aspose.Imaging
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
title: كيفية ضبط السطوع باستخدام Aspose.Imaging لـ Java
url: /ar/java/color-brightness-adjustments/aspose-imaging-java-image-brightness-guide/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تعديل السطوع باستخدام Aspose.Imaging for Java

## مقدمة

إذا كنت بحاجة إلى **كيفية تعديل السطوع** للصور داخل تطبيق Java، يوضح لك هذا الدليل بالضبط كيفية القيام بذلك. سواءً كنت تبني أداة تحرير صور، أو خط أنابيب معالجة دفعات، أو نظام تسمية تلقائي، فإن إتقان تحميل الصور، والتخزين المؤقت، وتصدير TIFF سيجعل شفرتك أسرع وأكثر موثوقية. يدعم Aspose.Imaging for Java **150+ image formats** ويمكنه معالجة ملفات متعددة الميجابيكسل مع الحفاظ على استهلاك الذاكرة أقل من 200 MB، لذا ستحصل على كل من المرونة والأداء.

**ما ستتعلمه**

- كيفية إعداد Aspose.Imaging for Java.  
- **كيفية تحميل الصورة** من القرص أو الموارد.  
- كيفية **تخزين الصورة مؤقتًا** باستخدام `RasterImage` للحصول على أسرع أداء.  
- كيفية **تعديل السطوع** لصورة نقطية.  
- **كيفية حفظ ملفات TIFF** مع خيارات مخصصة.

## إجابات سريعة
- **ما هو الصنف الأساسي لتحميل الصور؟** `Image.load()` from the Aspose.Imaging library.  
- **أي طريقة تغير السطوع؟** `RasterImage.adjustBrightness(int value)`.  
- **هل أحتاج إلى تخزين الصورة مؤقتًا؟** تحسين الأداء عندما تقوم بتنفيذ عمليات متعددة على نفس الصورة.  
- **هل يمكنني حفظ النتيجة كملف TIFF؟** نعم، باستخدام `TiffOptions` مع `rasterImage.save()`.  
- **ما نسخة Java المطلوبة؟** Java 8 أو أعلى.

## ما هو تعديل سطوع الصورة؟

تعديل سطوع الصورة يغيّر شدة كل بكسل بإضافة إزاحة موحدة إلى قيم لونه. هذا يجعل الصورة بأكملها تبدو أكثر إضاءة عندما تكون الإزاحة موجبة أو أكثر ظلامًا عندما تكون سالبة، دون تعديل الصبغة أو التشبع، مع الحفاظ على توازن الألوان الأصلي.

## لماذا تستخدم Aspose.Imaging for Java؟

يعالج Aspose.Imaging **حتى صور بحجم 4000 × 4000 بكسل في أقل من ثانيتين** على خادم عادي ويدعم **150+ input and output formats**, بما في ذلك TIFF و PNG و JPEG و WebP. يقلل آلية التخزين المؤقت المدمجة من عمليات الإدخال/الإخراج بنسبة تصل إلى **70 %** عندما تخضع الصورة نفسها لتعديلات متعددة.

## المتطلبات المسبقة

- معرفة أساسية بـ Java (مفاهيم البرمجة الكائنية).  
- تثبيت JDK 8 أو أحدث.  
- بيئة تطوير متكاملة مثل IntelliJ IDEA أو Eclipse.  
- Maven أو Gradle لإدارة التبعيات.

## إعداد Aspose.Imaging for Java

### دمج Maven

أضف التبعية التالية إلى ملف `pom.xml` الخاص بك:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-imaging</artifactId>
    <version>25.5</version>
</dependency>
```

### دمج Gradle

قم بإدراج هذا في ملف `build.gradle` الخاص بك:

```gradle
compile(group: 'com.aspose', name: 'aspose-imaging', version: '25.5')
```

### تحميل مباشر

إذا كنت تفضّل نهجًا يدويًا، قم بتحميل أحدث JAR من [إصدارات Aspose.Imaging for Java](https://releases.aspose.com/imaging/java/).

#### الحصول على الترخيص

يمكنك البدء بتجربة مجانية عن طريق تحميل ترخيص مؤقت أو شراء ترخيص كامل إذا لزم الأمر. زر [صفحة الشراء](https://purchase.aspose.com/buy) للحصول على ترخيص واتبع التعليمات الموجودة على موقعهم للإعداد. لمزيد من المعلومات، راجع [موقع Aspose](https://purchase.aspose.com/temporary-license/).

## دليل التنفيذ

فيما يلي **دروس معالجة صور Java** يشرح لك كل خطوة. كتل الشيفرة لم تتغير عن المصدر الأصلي لضمان التوافق الكامل.

### تحميل صورة

تحميل الصور غالبًا ما يكون الخطوة الأولى في أي خط أنابيب لمعالجة الصور.

#### الخطوة 1: استيراد المكتبات المطلوبة
```java
import com.aspose.imaging.Image;
```

#### الخطوة 2: تحديد مسار الدليل
حدد الدليل الذي توجد فيه ملف الصورة:

```java
String YOUR_DOCUMENT_DIRECTORY = "YOUR_DOCUMENT_DIRECTORY/aspose-logo.jpg";
```

#### الخطوة 3: تحميل الصورة
`Image.load()` يقوم بتحميل ملف صورة إلى الذاكرة ويعيد كائن `Image` يمثل بيانات النقاط.

```java
Image loadImage() {
    return Image.load(YOUR_DOCUMENT_DIRECTORY);
}
```

## التحويل والتخزين المؤقت لـ RasterImage

يمكن للتخزين المؤقت أن يحسن الأداء بشكل كبير، خاصةً عندما تحتاج إلى تطبيق عدة عمليات على نفس الصورة.

#### تعريف
`RasterImage` هو الصنف الأساسي في Aspose.Imaging للتعامل على مستوى البكسل؛ يوفر وصولًا مباشرًا إلى بيانات البت ماب ويدعم التخزين المؤقت في الذاكرة.

#### الخطوة 1: استيراد المكتبات المطلوبة
```java
import com.aspose.imaging.RasterImage;
```

#### الخطوة 2: معالجة الصورة كـ RasterImage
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

## تعديل سطوع الصورة

الآن بعد أن تم تخزين الصورة مؤقتًا، يمكنك تعديل سطوعها بأمان.

#### تعريف
`RasterImage.adjustBrightness(int value)` يغيّر سطوع كل بكسل بالقيمة الصحيحة المقدمة (‑255 إلى 255)، حيث القيم الموجبة تجعل الصورة أكثر إضاءة والقيم السالبة تجعلها أكثر ظلامًا.

#### الخطوة 1: استيراد المكتبات المطلوبة
```java
import com.aspose.imaging.RasterImage;
```

#### الخطوة 2: تعديل سطوع الـ RasterImage
```java
void adjustBrightness(RasterImage rasterImage) {
    // Increase or decrease brightness by a value (e.g., 70)
    rasterImage.adjustBrightness(70);
}
```

## حفظ الصورة كملف TIFF

أخيرًا، ستتعلم **كيفية حفظ ملفات TIFF** بالإعدادات المطلوبة.

#### تعريف
`TiffOptions` يضبط إعدادات الضغط، وعدد البتات لكل عينة، وإعدادات الفوتومتريك لإخراج TIFF، مما يضمن التوافق مع الأدوات اللاحقة.

#### الخطوة 1: استيراد المكتبات المطلوبة
```java
import com.aspose.imaging.fileformats.tiff.enums.TiffExpectedFormat;
import com.aspose.imaging.fileformats.tiff.enums.TiffPhotometrics;
import com.aspose.imaging.imageoptions.TiffOptions;
```

#### الخطوة 2: تكوين خيارات TIFF وحفظ الصورة
```java
void saveAsTiff(RasterImage rasterImage) {
    TiffOptions tiffOptions = new TiffOptions(TiffExpectedFormat.Default);
    tiffOptions.setBitsPerSample(new int[]{8, 8, 8});
    tiffOptions.setPhotometric(TiffPhotometrics.Rgb);

    String YOUR_OUTPUT_DIRECTORY = "YOUR_OUTPUT_DIRECTORY/AdjustBrightness_out.tiff";
    rasterImage.save(YOUR_OUTPUT_DIRECTORY, tiffOptions);
}
```

## كيفية تعديل السطوع في صور Java باستخدام Aspose.Imaging؟

لتعديل السطوع، قم أولاً بتحميل ملف المصدر باستخدام `Image.load()`، ثم حوّل كائن `Image` الناتج إلى `RasterImage`. استدعِ `adjustBrightness(int value)` على الـ raster، حيث تتراوح القيمة من –255 (الأكثر ظلامًا) إلى 255 (الأكثر إضاءة). أخيرًا، احفظ الـ raster المعدل باستخدام `TiffOptions` أو أي تنسيق آخر تختاره.

## المشكلات الشائعة والحلول

| المشكلة | الحل |
|-------|----------|
| `OutOfMemoryError` على ملفات كبيرة | تمكين التخزين المؤقت (`rasterImage.cacheData()`) ومعالجة الصور في قطع أصغر. |
| تغيير السطوع غير مرئي | تأكد من أن قيمة التعديل ضمن النطاق المقبول (‑255 إلى 255). |
| فشل حفظ TIFF | تحقق من إعدادات `TiffOptions`، خاصةً `BitsPerSample` و `Photometric`. |

## الأسئلة المتكررة

**س: ما هو الحد الأدنى لإصدار JDK المطلوب؟**  
ج: Java 8 أو أعلى.

**س: كيف يمكنني الحصول على نسخة تجريبية مجانية من Aspose.Imaging؟**  
ج: قم بتحميل ترخيص مؤقت من [موقع Aspose](https://purchase.aspose.com/temporary-license/).

**س: هل التخزين المؤقت ضروري لكل عملية على الصورة؟**  
ج: يُنصح بالتخزين المؤقت عندما تقوم بتنفيذ عمليات متعددة على نفس الصورة؛ فهو يقلل من عبء الإدخال/الإخراج.

**س: هل يمكنني تعديل خصائص أخرى غير السطوع؟**  
ج: نعم، يدعم Aspose.Imaging أيضًا التباين، وتصحيح الجاما، وأكثر.

**س: ما هي الأخطاء الشائعة عند حفظ ملفات TIFF؟**  
ج: نسيان ضبط `BitsPerSample` أو استخدام قيمة `Photometric` غير مدعومة قد يسبب أخطاءً أثناء التشغيل.

## الموارد

- [توثيق Aspose.Imaging](https://reference.aspose.com/imaging/java/)
- [تحميل Aspose.Imaging for Java](https://releases.aspose.com/imaging/java/)
- [شراء تراخيص](https://purchase.aspose.com/buy)
- [عروض التجربة المجانية](https://releases.aspose.com/imaging/java/)
- [معلومات الترخيص المؤقت](https://purchase.aspose.com/temporary-license/)
- [منتدى دعم Aspose](https://forum.aspose.com/c/imaging/14)

---

**آخر تحديث:** 2026-12-23  
**تم الاختبار مع:** Aspose.Imaging 25.5 for Java  
**المؤلف:** Aspose

## دروس ذات صلة

- [تحميل وحفظ صور TIFF بكفاءة في Java باستخدام Aspose.Imaging](/imaging/java/image-loading-saving/aspose-imaging-java-tiff-image-saving/)
- [معالجة صور Java باستخدام Aspose.Imaging: التحميل، التحسين والحفظ](/imaging/java/image-loading-saving/java-image-processing-aspose-imaging-load-adjust-save/)
- [معالجة صور Java باستخدام Aspose.Imaging: التحميل، التخزين المؤقت والقص](/imaging/java/getting-started/java-image-processing-aspose-imaging-load-cache-crop/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
---
date: '2026-12-12'
description: Aspose.Imaging kullanarak Java'da TIFF sayfalarını nasıl döndüreceğinizi
  ve toplu olarak dışa aktaracağınızı öğrenin. Adım adım rehber, kurulum, sayfa döndürme,
  memory‑efficient processing ve best practices kapsar.
keywords:
- rotate tiff pages java
- batch tiff processing java
- Aspose.Imaging Java
- multi‑page TIFF export
lastmod: '2026-12-12'
og_description: Aspose.Imaging kullanarak Java'da TIFF sayfalarını nasıl döndüreceğinizi
  ve toplu olarak dışa aktaracağınızı öğrenin. Adım adım rehber, kurulum, sayfa döndürme,
  memory‑efficient processing ve best practices kapsar.
og_image_alt: 'Developer guide: rotate TIFF pages in Java using Aspose.Imaging'
og_title: Java'da TIFF sayfalarını nasıl döndürür ve Aspose ile dışa aktarılır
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
title: Java'da TIFF sayfalarını nasıl döndürür ve Aspose ile dışa aktarılır
url: /tr/java/batch-processing-multi-threading/batch-process-export-tiff-aspose-imaging-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java'da TIFF sayfalarını döndürme ve Aspose ile dışa aktarma

### Giriş

Eğer **Java'da TIFF sayfalarını döndürme** ve sonucu verimli bir şekilde dışa aktarma ihtiyacınız varsa, özellikle çok sayfalı belgelerle çalışıyorsanız bu eğitim sizin için. Bir TIFF dosyasını yükleyip, her sayfayı döndürüp yeni bir dosya olarak kaydeden gerçek bir örnek üzerinden geçeceğiz—böylece bellek kullanımını düşük tutacağız. Sonunda Aspose.Imaging'in Java projelerinde yüksek performanslı görüntü işleme için neden birincil tercih olduğunu göreceksiniz.

**Öğrenecekleriniz**
- Aspose.Imaging'i bir Java projesine ekleme.  
- **PageExportingAction**'ı kullanarak **çok sayfalı TIFF** dosyalarını işleme.  
- Her sayfayı otomatik olarak 90° döndürme.  
- JVM yığını tükenmeden toplu işlenmiş TIFF'i dışa aktarma.

## Hızlı cevaplar
`TiffImage` sınıfı çok sayfalı TIFF görüntüsünü temsil eder ve sayfaları yükleme, düzenleme ve kaydetme yöntemleri sağlar.

- **TIFF işleme için birincil sınıf nedir?** Aspose.Imaging'den `TiffImage`.  
- **Her sayfayı nasıl döndürürüm?** Bir `PageExportingAction` uygulayın ve sayfada `rotate(90)` çağırın.  
- **Lisans gerekli mi?** Lisans su işaretlerini kaldırır ve tam işlevselliği açar.  
- **Büyük dosyaları işleyebilir miyim?** Evet—`try‑with‑resources` kullanın ve isteğe bağlı olarak `System.gc()` ile belleği serbest bırakın.  
- **Çoklu iş parçacığı desteği var mı?** Aspose.Imaging içinde doğrudan yok, ancak Java eşzamanlılık araçlarıyla dosya seviyesinde paralelleştirebilirsiniz.

## Java'da TIFF sayfalarını nasıl döndürürüm?
Kaynak TIFF dosyasını yükleyin, her sayfayı 90° döndüren bir sayfa‑dışa aktarma eylemi yapılandırın ve ardından değiştirilmiş görüntüyü yeni bir TIFF olarak kaydedin. Bu iş akışı iki net adıma bölünmüştür—yükleme ve işleme—böylece kod kısa ve anlaşılır kalır, kütüphane ise akışlı işleme sayesinde bellek kullanımını düşük tutar.

### Adım 1: kaynak TIFF dosyasını yükle
Giriş ve çıkış dizinlerini tanımlayın, ardından Aspose.Imaging'i işlemek istediğiniz dosyaya yönlendirin.

```java
String dataDir = "YOUR_DOCUMENT_DIRECTORY";
String fileName = "10MB_Tif.tif";
String inputFileName = Path.combine(dataDir, fileName);
```

### Adım 2: bir sayfa dışa aktarma eylemi ayarla (tiff dosyası döndürme)
`PageExportingAction`, dışa aktarım sırasında her sayfa için özel kod çalıştırmanıza olanak tanıyan bir Aspose.Imaging sınıfıdır. Her sayfayı 90 derece döndüren bir `PageExportingAction` oluşturun. Bu eylem çok sayfalı TIFF'teki her sayfa için çalışır.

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

#### Neden bu önemli
- **PageExportingAction** her sayfa üzerinde ince ayar kontrolü sağlar, çok sayfalı TIFF senaryoları için idealdir.  
- Açık `System.gc()` çağrısı, çok büyük dosyaları işlerken bellek kullanımını düşük tutmaya yardımcı olur.

### Adım 3: çalıştır ve doğrula
Programı çalıştırın. İşlem tamamlandığında `ExportTiffBatchMode_output.tif` dosyasını çıkış klasörünüzde bulacaksınız; her sayfa belirtilen şekilde döndürülmüş olacaktır.

## Aspose.Imaging for Java nedir?

Aspose.Imaging for Java, **100+ görüntü formatını** destekleyen kapsamlı bir görüntü‑işleme kütüphanesidir; çok sayfalı TIFF, JPEG, PNG, BMP ve GIF bunlardan sadece birkaçıdır. Akışlı işleme motoru sayesinde, tüm belgeyi belleğe yüklemeden **500 sayfaya kadar** TIFF dosyalarını işleyebilir.

## Toplu TIFF işleme için Aspose.Imaging neden kullanılmalı?
- **Tam format desteği** – Çok sayfalı TIFF, JPEG, PNG, BMP ve daha fazlasını işler.  
- **Bellek‑verimli** – Akışlı yükleme ve sayfa‑sayfa işleme yığın baskısını azaltır; 300 sayfalı bir TIFF 150 MB'den az RAM tüketir.  
- **Zengin API** – `PageExportingAction` gibi yerleşik eylemler, tekrarlayan kod yazmadan özel mantık eklemenizi sağlar.  

## Önkoşullar
- **Aspose.Imaging for Java** (Maven, Gradle veya doğrudan indirme yoluyla temin edilebilir).  
- **JDK 8+** yüklü ve yapılandırılmış.  
- Java sözdizimi ve proje yapı araçlarıyla temel aşinalık.

## Aspose.Imaging for Java kurulumu

Aşağıda kütüphaneyi projenize eklemenin üç desteklenen yolu verilmiştir.

### Maven
Aşağıdaki bağımlılığı `pom.xml` dosyanıza ekleyin:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-imaging</artifactId>
    <version>25.5</version>
</dependency>
```

### Gradle
`build.gradle` dosyanıza bu satırı ekleyin:

```gradle
compile(group: 'com.aspose', name: 'aspose-imaging', version: '25.5')
```

### Doğrudan indirme
En son JAR dosyasını [Aspose.Imaging for Java releases](https://releases.aspose.com/imaging/java/) adresinden de alabilirsiniz.

#### Lisans edinme
Tüm özellikleri açmak için bir lisans edinin:
- **Ücretsiz deneme** – Kısa bir süre sınırsız keşfetme.  
- **Geçici lisans** – Kısa vadeli projeler için ideal.  
- **Tam satın alma** – Üretim kullanımı için önerilir.

#### Temel başlatma
Uygulama başlangıcında lisansınızı yükleyin:

```java
// Load the license if available
License license = new License();
license.setLicense("path_to_your_license_file.lic");
```

## Özel sayfa dışa aktarma eylemleri
Daha karmaşık işlemler (ör. filtre uygulama, çözünürlük değiştirme) gerekiyorsa `PageExportingAction` sınıfını kendi mantığınızla genişletin. Bu esneklik, çözümün karmaşık boru hatları için ölçeklenebilir olmasını sağlar.

## Pratik uygulamalar

| Senaryo | Toplu dışa aktarma nasıl yardımcı olur |
|----------|----------------------------|
| **Tıbbi görüntüleme** | İleri analiz için çok sayfalı DICOM türevi TIFF'leri döndürüp dışa aktar. |
| **Arşivleme** | Büyük taranmış belge koleksiyonlarını tekdüze yönlendirilmiş TIFF'lere dönüştür. |
| **Baskı hizmetleri** | Doğru sayfa yönlendirmesini sağlayarak yüksek çözünürlüklü TIFF'leri büyük formatlı yazıcılar için hazırla. |

## Performans değerlendirmeleri
- **Garbage collection** – `System.gc()` sadece gerektiğinde çağırın; aşırı kullanım performansı düşürebilir.  
- **Kaynak yönetimi** – `try‑with‑resources` bloğu dosya tutucularının hızlıca serbest bırakılmasını garanti eder.  
- **JVM yığını** – Çok büyük dosyalar için yığın boyutunu (`-Xmx2G` veya daha yüksek) artırarak `OutOfMemoryError` hatasından kaçının.

## Sonuç
Artık **Java'da TIFF sayfalarını döndürme** ve Aspose.Imaging kullanarak toplu dışa aktarma için eksiksiz, üretim‑hazır bir yönteme sahipsiniz. Yaklaşım bellek‑verimli, genişletmesi kolay ve çeşitli sektörlerde kullanılabilir.

### Sonraki adımlar
- Diğer sayfa işlemlerini (ör. ölçekleme, renk dönüşümü) deneyin.  
- Bu rutini Java’nın `ExecutorService`i ile birleştirerek birden fazla TIFF dosyasını paralel işleyin.  
- Meta veri düzenleme veya format dönüşümü gibi ek Aspose.Imaging yeteneklerini keşfedin.

## Sıkça Sorulan Sorular

**S: Çok büyük TIFF dosyalarını nasıl yönetirim?**  
C: JVM yığını boyutunu (`-Xmx2G` veya daha fazla) artırın ve `PageExportingAction`'a güvenerek sayfaları tek tek işleyin; bu, bellek kullanımını düşük tutar.

**S: Aspose.Imaging diğer görüntü formatlarını işleyebilir mi?**  
C: Evet, JPEG, PNG, BMP, GIF ve daha fazlasını destekler. Tam listeyi [documentation](https://reference.aspose.com/imaging/java/) adresinde bulabilirsiniz.

**S: Toplu işleme için yerleşik çoklu iş parçacığı var mı?**  
C: Aspose.Imaging dahili bir iş parçacığı mekanizması sunmaz, ancak Java’nın `ExecutorService`i veya paralel akışlarıyla paralel işleme düzenleyebilirsiniz.

**S: Ücretsiz denemenin sınırlamaları nelerdir?**  
C: Deneme sürümü su işaretleri ekler ve zaman sınırlıdır. Kısıtlamasız kullanım için geçici veya tam bir lisans edinin.

**S: Sorun yaşarsam nereden yardım alabilirim?**  
C: Topluluk desteği ve resmi Aspose desteği için [support forum](https://forum.aspose.com/c/imaging/14) adresini ziyaret edin.

## Kaynaklar

- **Dokümantasyon**: Ayrıntılı kılavuzlar ve API referansları [Aspose.Imaging for Java documentation](https://reference.aspose.com/imaging/java/) adresinde
- **İndirme**: En son sürümler [Aspose.Imaging for Java downloads](https://releases.aspose.com/imaging/java/) adresinde
- **Satın Alma**: Lisansınızı [Aspose's purchase page](https://purchase.aspose.com/buy) üzerinden edinin
- **Ücretsiz deneme**: Özellikleri [free trial version](https://releases.aspose.com/imaging/java/) ile keşfetmeye başlayın
- **Geçici lisans**: Geçici lisans için [Aspose's temporary license page](https://purchase.aspose.com/temporary-license/) adresine başvurun
- **Destek**: Herhangi bir sorunuz için [support forum](https://forum.aspose.com/c/imaging/14) adresini ziyaret edin

---

**Son Güncelleme:** 2026-12-12  
**Test Edilen Versiyon:** Aspose.Imaging 25.5 for Java  
**Yazar:** Aspose

## İlgili Eğitimler

- [Aspose.Imaging ile çok sayfalı tiff java işleme](/imaging/java/image-conversion-and-optimization/raster-image-frame-saving/)
- [Aspose.Imaging for Java ile Çok Sayfalı TIFF Çerçevelerini Bölme](/imaging/java/image-conversion-and-optimization/tiff-image-frame-splitting/)
- [Aspose.Imaging ile Java'da Verimli TIFF Çerçeve İşleme](/imaging/java/format-specific-operations/master-tiff-frame-processing-aspose-imaging-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
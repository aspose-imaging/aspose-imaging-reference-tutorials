---
date: '2026-12-23'
description: Aspose.Imaging for Java kullanarak görüntülerin parlaklığını nasıl ayarlayacağınızı
  öğrenin; görüntü yükleme, önbellekleme ve TIFF dosyalarını verimli bir şekilde kaydetme
  konularını kapsar.
keywords:
- how to adjust brightness
- load image java
- cache image java
- java image manipulation tutorial
- Aspose.Imaging for Java
lastmod: '2026-12-23'
og_description: Aspose.Imaging kullanarak Java görüntülerinde parlaklığı nasıl ayarlayacağınızı
  öğrenin. Görüntüyü yükleme, önbellekleme, parlaklığı değiştirme ve TIFF dosyalarını
  birkaç adımda verimli bir şekilde kaydetme konularını keşfedin.
og_image_alt: Guide showing Java code to adjust image brightness with Aspose.Imaging
og_title: Aspose.Imaging ile Java görüntülerinde parlaklığı ayarlama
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
title: Aspose.Imaging for Java ile Parlaklığı Ayarlama
url: /tr/java/color-brightness-adjustments/aspose-imaging-java-image-brightness-guide/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Imaging for Java ile parlaklığı ayarlama

## Giriş

Java uygulamanız içinde resimlerin **parlaklığını nasıl ayarlayacağınızı** öğrenmek istiyorsanız, bu kılavuz tam olarak bunu gösterir. Fotoğraf düzenleme aracı, toplu işleme hattı veya otomatik etiketleme sistemi geliştiriyor olun, görüntü yükleme, önbellekleme ve TIFF dışa aktarma konularında uzmanlaşmak kodunuzu daha hızlı ve daha güvenilir hâle getirecektir. Aspose.Imaging for Java **150+ görüntü formatını** destekler ve bellek kullanımını 200 MB altında tutarak çok megapiksel dosyaları işleyebilir; böylece esneklik ve performansı bir arada elde edersiniz.

**Öğrenecekleriniz**

- Aspose.Imaging for Java nasıl kurulur.  
- **Resmi diskten veya kaynaklardan nasıl yüklersiniz**.  
- **RasterImage** ile görüntüyü önbelleğe alarak optimal hız elde etme.  
- **Raster görüntünün parlaklığını nasıl ayarlarsınız**.  
- **TIFF** dosyalarını özel seçeneklerle nasıl kaydedersiniz.

## Hızlı yanıtlar
- **Görüntüleri yüklemek için birincil sınıf nedir?** Aspose.Imaging kütüphanesinden `Image.load()`.  
- **Parlaklığı değiştiren yöntem hangisidir?** `RasterImage.adjustBrightness(int value)`.  
- **Görüntüyü önbelleğe almam gerekiyor mu?** Aynı görüntü üzerinde birden fazla işlem yapıyorsanız önbellekleme performansı artırır.  
- **Sonucu TIFF olarak kaydedebilir miyim?** Evet, `TiffOptions` ile `rasterImage.save()` kullanarak.  
- **Gerekli Java sürümü nedir?** Java 8 veya üzeri.

## Görüntü parlaklığı ayarlama nedir?

Görüntü parlaklığı ayarlama, her pikselin renk değerlerine sabit bir ofset ekleyerek yoğunluğunu değiştirir. Ofset pozitif olduğunda tüm resim daha aydınlık, negatif olduğunda daha karanlık hâle gelir; renk tonu veya doygunluk değiştirilmez, orijinal renk dengesi korunur.

## Neden Aspose.Imaging for Java kullanmalı?

Aspose.Imaging, tipik bir sunucuda **2 saniyenin altında 4000 × 4000 piksel** görüntü işleyebilir ve **150+ giriş ve çıkış formatını** destekler; TIFF, PNG, JPEG ve WebP bunların arasındadır. Yerleşik önbellekleme mekanizması, aynı görüntü üzerinde birden çok düzenleme yapıldığında I/O yükünü **%70’e kadar** azaltır.

## Önkoşullar

- Temel Java bilgisi (nesne‑yönelimli kavramlar).  
- JDK 8 veya daha yeni bir sürüm yüklü.  
- IntelliJ IDEA veya Eclipse gibi bir IDE.  
- Bağımlılık yönetimi için Maven veya Gradle.

## Aspose.Imaging for Java kurulumu

### Maven entegrasyonu

`pom.xml` dosyanıza aşağıdaki bağımlılığı ekleyin:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-imaging</artifactId>
    <version>25.5</version>
</dependency>
```

### Gradle entegrasyonu

`build.gradle` dosyanıza şunu ekleyin:

```gradle
compile(group: 'com.aspose', name: 'aspose-imaging', version: '25.5')
```

### Doğrudan indirme

Manuel bir yaklaşım tercih ediyorsanız, en yeni JAR dosyasını [Aspose.Imaging for Java releases](https://releases.aspose.com/imaging/java/) adresinden indirin.

#### Lisans edinme

Ücretsiz deneme sürümü olarak geçici bir lisans indirebilir veya ihtiyacınız olduğunda tam lisans satın alabilirsiniz. Lisans edinmek için [satın alma sayfasını](https://purchase.aspose.com/buy) ziyaret edin ve web sitelerinde verilen talimatları izleyerek kurulumu tamamlayın. Daha fazla bilgi için [Aspose web sitesini](https://purchase.aspose.com/temporary-license/) inceleyin.

## Uygulama rehberi

Aşağıda, her adımı size gösteren bir **java görüntü işleme öğreticisi** bulunmaktadır. Kod blokları, tam uyumluluk sağlamak amacıyla orijinal kaynaktan değiştirilmemiştir.

### Görüntü yükleme

Görüntü yükleme, genellikle herhangi bir görüntü‑işleme hattının ilk adımıdır.

#### Adım 1: Gerekli kütüphaneleri içe aktar
```java
import com.aspose.imaging.Image;
```

#### Adım 2: Dizin yolunu tanımla
Görüntü dosyasının bulunduğu dizini ayarlayın:

```java
String YOUR_DOCUMENT_DIRECTORY = "YOUR_DOCUMENT_DIRECTORY/aspose-logo.jpg";
```

#### Adım 3: Görüntüyü yükle
`Image.load()` bir görüntü dosyasını belleğe yükler ve raster veriyi temsil eden bir `Image` nesnesi döndürür.

```java
Image loadImage() {
    return Image.load(YOUR_DOCUMENT_DIRECTORY);
}
```

## RasterImage önbellekleme ve dönüştürme

Önbellekleme, özellikle aynı görüntü üzerinde birkaç işlem uygulamanız gerektiğinde performansı büyük ölçüde artırabilir.

#### Tanım bağlantısı
`RasterImage`, Aspose.Imaging’in piksel‑seviyesinde manipülasyon için çekirdek sınıfıdır; bitmap verisine doğrudan erişim sağlar ve bellek içi önbellekleme destekler.

#### Adım 1: Gerekli kütüphaneleri içe aktar
```java
import com.aspose.imaging.RasterImage;
```

#### Adım 2: Görüntüyü RasterImage olarak işle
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

## Görüntü parlaklığını ayarlama

Görüntü önbelleğe alındıktan sonra, parlaklığını güvenle ayarlayabilirsiniz.

#### Tanım bağlantısı
`RasterImage.adjustBrightness(int value)` her pikselin parlaklığını verilen tam sayı (‑255 ile 255 arasında) kadar kaydırır; pozitif değerler aydınlatır, negatif değerler karartır.

#### Adım 1: Gerekli kütüphaneleri içe aktar
```java
import com.aspose.imaging.RasterImage;
```

#### Adım 2: RasterImage’ın parlaklığını ayarla
```java
void adjustBrightness(RasterImage rasterImage) {
    // Increase or decrease brightness by a value (e.g., 70)
    rasterImage.adjustBrightness(70);
}
```

## Görüntüyü TIFF olarak kaydetme

Son olarak, **TIFF** dosyalarını istediğiniz ayarlarla nasıl kaydedeceğinizi öğreneceksiniz.

#### Tanım bağlantısı
`TiffOptions`, TIFF çıktısı için sıkıştırma, bit‑per‑sample ve fotometrik ayarları yapılandırır; böylece sonraki araçlarla uyumluluk sağlanır.

#### Adım 1: Gerekli kütüphaneleri içe aktar
```java
import com.aspose.imaging.fileformats.tiff.enums.TiffExpectedFormat;
import com.aspose.imaging.fileformats.tiff.enums.TiffPhotometrics;
import com.aspose.imaging.imageoptions.TiffOptions;
```

#### Adım 2: TIFF seçeneklerini yapılandır ve görüntüyü kaydet
```java
void saveAsTiff(RasterImage rasterImage) {
    TiffOptions tiffOptions = new TiffOptions(TiffExpectedFormat.Default);
    tiffOptions.setBitsPerSample(new int[]{8, 8, 8});
    tiffOptions.setPhotometric(TiffPhotometrics.Rgb);

    String YOUR_OUTPUT_DIRECTORY = "YOUR_OUTPUT_DIRECTORY/AdjustBrightness_out.tiff";
    rasterImage.save(YOUR_OUTPUT_DIRECTORY, tiffOptions);
}
```

## Aspose.Imaging ile Java görüntülerinde parlaklık nasıl ayarlanır?

Parlaklığı ayarlamak için önce `Image.load()` ile kaynak dosyayı yükleyin, ardından elde edilen `Image` nesnesini `RasterImage` tipine dönüştürün. `adjustBrightness(int value)` metodunu raster üzerinde çağırın; değer –255 (en karanlık) ile 255 (en aydınlık) arasında olmalıdır. Son olarak, değiştirilmiş raster’ı `TiffOptions` ya da tercih ettiğiniz başka bir formatla kaydedin.

## Yaygın sorunlar ve çözümler

| Sorun | Çözüm |
|-------|----------|
| Büyük dosyalarda `OutOfMemoryError` | Önbellekleme (`rasterImage.cacheData()`) etkinleştirin ve daha küçük parçalar halinde işleyin. |
| Parlaklık değişikliği görünmüyor | Ayar değerinin kabul edilen aralıkta (‑255‑255) olduğundan emin olun. |
| TIFF kaydetme başarısız | `TiffOptions` ayarlarını, özellikle `BitsPerSample` ve `Photometric` değerlerini kontrol edin. |

## Sıkça sorulan sorular

**S: Minimum JDK sürümü nedir?**  
C: Java 8 veya üzeri.

**S: Aspose.Imaging’in ücretsiz deneme sürümünü nasıl alabilirim?**  
C: [Aspose web sitesinden](https://purchase.aspose.com/temporary-license/) geçici bir lisans indirerek.

**S: Her görüntü işlemi için önbellekleme gerekli mi?**  
C: Aynı görüntü üzerinde birden çok işlem yapıyorsanız önbellekleme önerilir; I/O yükünü azaltır.

**S: Parlaklık dışında başka özellikleri de ayarlayabilir miyim?**  
C: Evet, Aspose.Imaging kontrast, gama düzeltmesi ve daha fazlasını da destekler.

**S: TIFF dosyalarını kaydederken tipik tuzaklar nelerdir?**  
C: `BitsPerSample` ayarını atlamak veya desteklenmeyen bir `Photometric` değeri kullanmak çalışma zamanı hatalarına yol açabilir.

## Kaynaklar

- [Aspose.Imaging Documentation](https://reference.aspose.com/imaging/java/)
- [Download Aspose.Imaging for Java](https://releases.aspose.com/imaging/java/)
- [Purchase Licenses](https://purchase.aspose.com/buy)
- [Free Trial Offerings](https://releases.aspose.com/imaging/java/)
- [Temporary License Information](https://purchase.aspose.com/temporary-license/)
- [Aspose Support Forum](https://forum.aspose.com/c/imaging/14)

---

**Son Güncelleme:** 2026-12-23  
**Test Edilen Versiyon:** Aspose.Imaging 25.5 for Java  
**Yazar:** Aspose

## İlgili Öğreticiler

- [Efficiently Load & Save TIFF Images in Java with Aspose.Imaging](/imaging/java/image-loading-saving/aspose-imaging-java-tiff-image-saving/)
- [Java Image Processing with Aspose.Imaging: Loading, Enhancing & Saving Images](/imaging/java/image-loading-saving/java-image-processing-aspose-imaging-load-adjust-save/)
- [Java Image Processing with Aspose.Imaging: Load, Cache, and Crop](/imaging/java/getting-started/java-image-processing-aspose-imaging-load-cache-crop/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
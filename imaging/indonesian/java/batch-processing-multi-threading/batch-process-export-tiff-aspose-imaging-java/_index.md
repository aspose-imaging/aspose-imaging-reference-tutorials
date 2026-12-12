---
date: '2026-12-12'
description: Pelajari cara memutar halaman TIFF di Java dan mengekspornya secara batch
  menggunakan Aspose.Imaging. Panduan langkah demi langkah yang mencakup penyiapan,
  pemutaran halaman, pemrosesan efisien memori, dan praktik terbaik.
keywords:
- rotate tiff pages java
- batch tiff processing java
- Aspose.Imaging Java
- multi‑page TIFF export
lastmod: '2026-12-12'
og_description: Pelajari cara memutar halaman TIFF di Java dan mengekspornya secara
  batch menggunakan Aspose.Imaging. Panduan langkah demi langkah yang mencakup penyiapan,
  pemutaran halaman, pemrosesan efisien memori, dan praktik terbaik.
og_image_alt: 'Developer guide: rotate TIFF pages in Java using Aspose.Imaging'
og_title: Cara memutar halaman TIFF di Java dan mengekspor dengan Aspose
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
title: Cara memutar halaman TIFF di Java dan mengekspor dengan Aspose
url: /id/java/batch-processing-multi-threading/batch-process-export-tiff-aspose-imaging-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara memutar halaman TIFF di Java dan mengekspor dengan Aspose

### Pendahuluan

Jika Anda perlu **memutar halaman TIFF di Java** dan mengekspor hasilnya secara efisien, terutama saat bekerja dengan dokumen multi‑page, tutorial ini untuk Anda. Kami akan membahas contoh dunia nyata yang memuat TIFF, memutar setiap halaman, dan menyimpan file baru—semua sambil menjaga penggunaan memori tetap rendah. Pada akhir tutorial Anda akan melihat mengapa Aspose.Imaging menjadi pilihan utama untuk penanganan gambar berperforma tinggi dalam proyek Java.

**Apa yang akan Anda pelajari**
- Menambahkan Aspose.Imaging ke proyek Java.  
- Menggunakan **PageExportingAction** untuk memproses file **multi‑page TIFF**.  
- Memutar setiap halaman sebesar 90° secara otomatis.  
- Mengekspor TIFF yang diproses batch tanpa menghabiskan heap JVM.

## Jawaban Cepat
Kelas `TiffImage` mewakili gambar TIFF multi‑page dan menyediakan metode untuk memuat, mengedit, dan menyimpan halaman.

- **Apa kelas utama untuk penanganan TIFF?** `TiffImage` dari Aspose.Imaging.  
- **Bagaimana cara memutar setiap halaman?** Implementasikan `PageExportingAction` dan panggil `rotate(90)` pada halaman.  
- **Apakah saya memerlukan lisensi?** Lisensi menghapus watermark dan membuka semua fungsi.  
- **Bisakah saya memproses file besar?** Ya—gunakan try‑with‑resources dan opsional `System.gc()` untuk membebaskan memori.  
- **Apakah multi‑threading didukung?** Tidak secara langsung di Aspose.Imaging, tetapi Anda dapat memparalelkan pada tingkat file dengan utilitas concurrency Java.

## Cara memutar halaman TIFF di Java?
Muat file TIFF sumber, konfigurasikan aksi ekspor halaman yang memutar setiap halaman sebesar 90°, dan kemudian simpan gambar yang dimodifikasi sebagai TIFF baru. Alur kerja ini dibagi menjadi dua langkah jelas—pemuatan dan pemrosesan—sehingga kode tetap ringkas dan mudah dipahami, sementara perpustakaan menangani streaming untuk menjaga penggunaan memori tetap rendah.

### Langkah 1: muat file TIFF sumber
Definisikan direktori input dan output, lalu arahkan Aspose.Imaging ke file yang ingin Anda proses.

```java
String dataDir = "YOUR_DOCUMENT_DIRECTORY";
String fileName = "10MB_Tif.tif";
String inputFileName = Path.combine(dataDir, fileName);
```

### Langkah 2: siapkan aksi ekspor halaman (rotasi file tiff)
PageExportingAction adalah kelas Aspose.Imaging yang memungkinkan Anda menjalankan kode khusus untuk setiap halaman selama ekspor. Buat `PageExportingAction` yang memutar setiap halaman sebesar 90 derajat. Aksi ini berjalan untuk setiap halaman dalam TIFF multi‑page.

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

#### Mengapa ini penting
- **PageExportingAction** memberikan kontrol detail atas setiap halaman, ideal untuk skenario TIFF multi‑page.  
- Pemanggilan `System.gc()` secara eksplisit membantu menjaga penggunaan memori tetap rendah saat memproses file sangat besar.

### Langkah 3: jalankan dan verifikasi
Jalankan program. Setelah selesai, Anda akan menemukan `ExportTiffBatchMode_output.tif` di folder output Anda, dengan setiap halaman diputar sesuai spesifikasi.

## Apa itu Aspose.Imaging untuk Java?

Aspose.Imaging untuk Java adalah perpustakaan pemrosesan gambar komprehensif yang mendukung **100+ format gambar**, termasuk TIFF multi‑page, JPEG, PNG, BMP, dan GIF. Ia dapat menangani file TIFF hingga **500 halaman** tanpa memuat seluruh dokumen ke memori, berkat mesin pemrosesan streamingnya.

## Mengapa menggunakan Aspose.Imaging untuk pemrosesan batch TIFF?
- **Dukungan format lengkap** – Menangani TIFF multi‑page, JPEG, PNG, BMP, dan lainnya.  
- **Efisien memori** – Pemuatan streaming dan pemrosesan halaman per halaman mengurangi tekanan pada heap; TIFF 300‑halaman mengonsumsi kurang dari 150 MB RAM.  
- **API kaya** – Aksi bawaan seperti `PageExportingAction` memungkinkan Anda menyuntikkan logika khusus tanpa menulis kode boilerplate.

## Prasyarat
- **Aspose.Imaging untuk Java** (tersedia via Maven, Gradle, atau unduhan langsung).  
- **JDK 8+** terpasang dan terkonfigurasi.  
- Pemahaman dasar tentang sintaks Java dan alat build proyek.

## Menyiapkan Aspose.Imaging untuk Java

Berikut tiga cara yang didukung untuk menambahkan perpustakaan ke proyek Anda.

### Maven
Tambahkan dependensi berikut ke file `pom.xml` Anda:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-imaging</artifactId>
    <version>25.5</version>
</dependency>
```

### Gradle
Sertakan baris ini dalam file `build.gradle` Anda:

```gradle
compile(group: 'com.aspose', name: 'aspose-imaging', version: '25.5')
```

### Unduhan langsung
Anda juga dapat mengunduh JAR terbaru dari [Aspose.Imaging for Java releases](https://releases.aspose.com/imaging/java/).

#### Akuisisi lisensi
Untuk membuka semua fitur, dapatkan lisensi:
- **Uji coba gratis** – Jelajahi tanpa batas untuk periode singkat.  
- **Lisensi sementara** – Ideal untuk proyek jangka pendek.  
- **Pembelian penuh** – Disarankan untuk penggunaan produksi.

#### Inisialisasi dasar
Muat lisensi Anda saat aplikasi dimulai:

```java
// Load the license if available
License license = new License();
license.setLicense("path_to_your_license_file.lic");
```

## Aksi ekspor halaman khusus
Jika Anda memerlukan pemrosesan yang lebih canggih (mis., menerapkan filter, mengubah resolusi), perpanjang kelas `PageExportingAction` dengan logika Anda sendiri. Fleksibilitas ini membuat solusi dapat diskalakan untuk pipeline yang kompleks.

## Aplikasi praktis

| Skenario | Bagaimana ekspor batch membantu |
|----------|---------------------------------|
| **Pencitraan medis** | Putar dan ekspor TIFF multi‑page yang berasal dari DICOM untuk analisis selanjutnya. |
| **Pengarsipan** | Konversi koleksi dokumen hasil pemindaian besar menjadi TIFF dengan orientasi seragam. |
| **Layanan percetakan** | Siapkan TIFF resolusi tinggi untuk printer format besar dengan memastikan orientasi halaman yang tepat. |

## Pertimbangan kinerja
- **Garbage collection** – Panggil `System.gc()` hanya bila diperlukan; penggunaan berlebihan dapat menurunkan kinerja.  
- **Manajemen sumber daya** – Blok try‑with‑resources menjamin bahwa handle file dilepaskan dengan cepat.  
- **Heap JVM** – Untuk file sangat besar, tingkatkan ukuran heap (`-Xmx2G` atau lebih) untuk menghindari `OutOfMemoryError`.

## Kesimpulan
Anda kini memiliki metode lengkap, siap produksi untuk **memutar halaman TIFF di Java** dan mengekspornya secara batch menggunakan Aspose.Imaging. Pendekatan ini efisien memori, mudah diperluas, dan cocok untuk berbagai industri.

### Langkah selanjutnya
- Bereksperimen dengan operasi halaman lain (mis., skala, konversi warna).  
- Gabungkan rutinitas ini dengan `ExecutorService` Java untuk memproses beberapa file TIFF secara paralel.  
- Jelajahi kemampuan tambahan Aspose.Imaging seperti penyuntingan metadata atau konversi format.

## Pertanyaan yang sering diajukan

**Q: Bagaimana saya menangani file TIFF yang sangat besar?**  
A: Tingkatkan ukuran heap JVM (`-Xmx2G` atau lebih) dan bergantung pada `PageExportingAction` untuk memproses halaman satu per satu, yang menjaga penggunaan memori tetap rendah.

**Q: Apakah Aspose.Imaging dapat memproses format gambar lain?**  
A: Ya, mendukung JPEG, PNG, BMP, GIF, dan banyak lagi. Lihat daftar lengkap di [documentation](https://reference.aspose.com/imaging/java/).

**Q: Apakah ada multi‑threading bawaan untuk pemrosesan batch?**  
A: Aspose.Imaging tidak menyediakan threading internal, tetapi Anda dapat mengatur pemrosesan paralel dengan `ExecutorService` Java atau parallel streams.

**Q: Apa batasan versi uji coba gratis?**  
A: Versi uji coba menambahkan watermark dan memiliki batas waktu. Untuk penggunaan tanpa batas, dapatkan lisensi sementara atau penuh.

**Q: Di mana saya dapat mendapatkan bantuan jika mengalami masalah?**  
A: Kunjungi [support forum](https://forum.aspose.com/c/imaging/14) untuk bantuan komunitas dan dukungan resmi Aspose.

## Sumber daya

- **Dokumentasi**: Panduan detail dan referensi API di [Aspose.Imaging for Java documentation](https://reference.aspose.com/imaging/java/)
- **Unduhan**: Rilis terbaru tersedia di [Aspose.Imaging for Java downloads](https://releases.aspose.com/imaging/java/)
- **Pembelian**: Dapatkan lisensi melalui [Aspose's purchase page](https://purchase.aspose.com/buy)
- **Uji coba gratis**: Mulai menjelajahi fitur dengan [free trial version](https://releases.aspose.com/imaging/java/)
- **Lisensi sementara**: Minta lisensi sementara melalui [Aspose's temporary license page](https://purchase.aspose.com/temporary-license/)
- **Dukungan**: Untuk pertanyaan apa pun, kunjungi [support forum](https://forum.aspose.com/c/imaging/14)

---

**Terakhir Diperbarui:** 2026-12-12  
**Diuji Dengan:** Aspose.Imaging 25.5 for Java  
**Penulis:** Aspose

## Tutorial Terkait

- [Proses tiff multi-page java dengan Aspose.Imaging](/imaging/java/image-conversion-and-optimization/raster-image-frame-saving/)
- [Pisahkan Frame TIFF Multi Halaman dengan Aspose.Imaging untuk Java](/imaging/java/image-conversion-and-optimization/tiff-image-frame-splitting/)
- [Pemrosesan Frame TIFF Efisien di Java dengan Aspose.Imaging](/imaging/java/format-specific-operations/master-tiff-frame-processing-aspose-imaging-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
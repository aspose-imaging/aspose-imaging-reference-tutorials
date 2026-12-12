---
date: '2026-12-12'
description: Dowiedz się, jak obracać strony TIFF w Javie i eksportować je w trybie
  wsadowym przy użyciu Aspose.Imaging. Przewodnik krok po kroku obejmujący konfigurację,
  obrót stron, przetwarzanie oszczędzające pamięć oraz najlepsze praktyki.
keywords:
- rotate tiff pages java
- batch tiff processing java
- Aspose.Imaging Java
- multi‑page TIFF export
lastmod: '2026-12-12'
og_description: Dowiedz się, jak obracać strony TIFF w Javie i eksportować je w trybie
  wsadowym przy użyciu Aspose.Imaging. Przewodnik krok po kroku obejmujący konfigurację,
  obrót stron, przetwarzanie oszczędzające pamięć oraz najlepsze praktyki.
og_image_alt: 'Developer guide: rotate TIFF pages in Java using Aspose.Imaging'
og_title: Jak obracać strony TIFF w Javie i eksportować przy użyciu Aspose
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
title: Jak obracać strony TIFF w Javie i eksportować przy użyciu Aspose
url: /pl/java/batch-processing-multi-threading/batch-process-export-tiff-aspose-imaging-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak obrócić strony TIFF w Javie i wyeksportować przy użyciu Aspose

### Wprowadzenie

Jeśli potrzebujesz **obrócić strony TIFF w Javie** i wydajnie wyeksportować wynik, szczególnie przy pracy z dokumentami wielostronicowymi, ten samouczek jest dla Ciebie. Przeprowadzimy Cię przez rzeczywisty przykład, który wczytuje plik TIFF, obraca każdą stronę i zapisuje nowy plik — wszystko przy niskim zużyciu pamięci. Po zakończeniu zobaczysz, dlaczego Aspose.Imaging jest najlepszym wyborem do obsługi obrazów o wysokiej wydajności w projektach Java.

**Czego się nauczysz**
- Dodanie Aspose.Imaging do projektu Java.  
- Użycie **PageExportingAction** do przetwarzania **wielostronicowych plików TIFF**.  
- Automatyczne obracanie każdej strony o 90°.  
- Eksportowanie przetworzonego wsadowo TIFF bez wyczerpywania sterty JVM.

## Szybkie odpowiedzi
Klasa `TiffImage` reprezentuje wielostronicowy obraz TIFF i udostępnia metody do wczytywania, edytowania i zapisywania stron.

- **Jaka jest podstawowa klasa do obsługi TIFF?** `TiffImage` z Aspose.Imaging.  
- **Jak obrócić każdą stronę?** Zaimplementuj `PageExportingAction` i wywołaj `rotate(90)` na stronie.  
- **Czy potrzebna jest licencja?** Licencja usuwa znaki wodne i odblokowuje pełną funkcjonalność.  
- **Czy mogę przetwarzać duże pliki?** Tak — użyj try‑with‑resources oraz opcjonalnego `System.gc()` aby zwolnić pamięć.  
- **Czy obsługiwane jest wielowątkowość?** Nie bezpośrednio w Aspose.Imaging, ale możesz równolegle przetwarzać pliki na poziomie aplikacji przy użyciu narzędzi współbieżności Javy.

## Jak obrócić strony TIFF w Javie?
Wczytaj źródłowy plik TIFF, skonfiguruj akcję eksportu stron, która obraca każdą stronę o 90°, a następnie zapisz zmodyfikowany obraz jako nowy TIFF. Ten proces podzielony jest na dwa wyraźne kroki — wczytywanie i przetwarzanie — dzięki czemu kod pozostaje zwięzły i łatwy do zrozumienia, a biblioteka zajmuje się strumieniowaniem, aby utrzymać niskie zużycie pamięci.

### Krok 1: wczytaj źródłowy plik TIFF
Zdefiniuj katalogi wejściowy i wyjściowy, a następnie wskaż Aspose.Imaging plik, który chcesz przetworzyć.

```java
String dataDir = "YOUR_DOCUMENT_DIRECTORY";
String fileName = "10MB_Tif.tif";
String inputFileName = Path.combine(dataDir, fileName);
```

### Krok 2: skonfiguruj akcję eksportu stron (obrót pliku TIFF)
`PageExportingAction` to klasa Aspose.Imaging, która pozwala uruchomić własny kod dla każdej strony podczas eksportu. Utwórz `PageExportingAction`, który obraca każdą stronę o 90 stopni. Akcja jest wywoływana dla każdej strony w wielostronicowym TIFF.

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

#### Dlaczego to ważne
- **PageExportingAction** zapewnia precyzyjną kontrolę nad każdą stroną, idealną w scenariuszach wielostronicowych TIFF.  
- Jawne wywołanie `System.gc()` pomaga utrzymać niskie zużycie pamięci przy przetwarzaniu bardzo dużych plików.

### Krok 3: uruchom i zweryfikuj
Uruchom program. Po zakończeniu znajdziesz plik `ExportTiffBatchMode_output.tif` w folderze wyjściowym, z każdą stroną obróconą zgodnie z ustawieniami.

## Co to jest Aspose.Imaging dla Javy?

Aspose.Imaging dla Javy to kompleksowa biblioteka do przetwarzania obrazów, obsługująca **ponad 100 formatów**, w tym wielostronicowe TIFF, JPEG, PNG, BMP i GIF. Potrafi obsługiwać pliki TIFF o liczbie stron do **500**, nie ładując całego dokumentu do pamięci, dzięki strumieniowemu silnikowi przetwarzania.

## Dlaczego warto używać Aspose.Imaging do wsadowego przetwarzania TIFF?
- **Pełne wsparcie formatów** – Obsługuje wielostronicowe TIFF, JPEG, PNG, BMP i inne.  
- **Efektywność pamięciowa** – Strumieniowe wczytywanie i przetwarzanie stron po jednej zmniejsza obciążenie sterty; 300‑stronicowy TIFF zużywa mniej niż 150 MB RAM.  
- **Bogate API** – Wbudowane akcje takie jak `PageExportingAction` pozwalają wstrzyknąć własną logikę bez pisania zbędnego kodu.  

## Wymagania wstępne
- **Aspose.Imaging dla Javy** (dostępny przez Maven, Gradle lub bezpośrednie pobranie).  
- **JDK 8+** zainstalowany i skonfigurowany.  
- Podstawowa znajomość składni Javy oraz narzędzi budowania projektów.

## Konfiguracja Aspose.Imaging dla Javy

Poniżej trzy wspierane sposoby dodania biblioteki do projektu.

### Maven
Dodaj następującą zależność do pliku `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-imaging</artifactId>
    <version>25.5</version>
</dependency>
```

### Gradle
Umieść tę linię w pliku `build.gradle`:

```gradle
compile(group: 'com.aspose', name: 'aspose-imaging', version: '25.5')
```

### Bezpośrednie pobranie
Możesz także pobrać najnowszy JAR z [wydania Aspose.Imaging dla Javy](https://releases.aspose.com/imaging/java/).

#### Uzyskanie licencji
Aby odblokować wszystkie funkcje, zdobądź licencję:
- **Bezpłatna wersja próbna** – Przeglądaj bez ograniczeń przez krótki okres.  
- **Licencja tymczasowa** – Idealna dla krótkoterminowych projektów.  
- **Pełny zakup** – Rekomendowany do użytku produkcyjnego.

#### Podstawowa inicjalizacja
Załaduj licencję przy uruchamianiu aplikacji:

```java
// Load the license if available
License license = new License();
license.setLicense("path_to_your_license_file.lic");
```

## Niestandardowe akcje eksportu stron
Jeśli potrzebujesz bardziej zaawansowanego przetwarzania (np. stosowanie filtrów, zmiana rozdzielczości), rozszerz klasę `PageExportingAction` własną logiką. Ta elastyczność sprawia, że rozwiązanie jest skalowalne dla złożonych potoków.

## Praktyczne zastosowania

| Scenariusz | Jak eksport wsadowy pomaga |
|------------|----------------------------|
| **Obrazowanie medyczne** | Obróć i wyeksportuj wielostronicowe TIFF‑y pochodzące z DICOM do dalszej analizy. |
| **Archiwizacja** | Przekształć duże kolekcje zeskanowanych dokumentów w jednolicie zorientowane pliki TIFF. |
| **Usługi drukarskie** | Przygotuj wysokiej rozdzielczości TIFF‑y do drukarek wielkoformatowych, zapewniając prawidłową orientację stron. |

## Wskazówki dotyczące wydajności
- **Garbage collection** – Wywołuj `System.gc()` tylko w razie potrzeby; nadmierne użycie może obniżyć wydajność.  
- **Zarządzanie zasobami** – Blok `try‑with‑resources` gwarantuje szybkie zwolnienie uchwytów plików.  
- **Sterta JVM** – Dla bardzo dużych plików zwiększ rozmiar sterty (`-Xmx2G` lub więcej), aby uniknąć `OutOfMemoryError`.

## Podsumowanie
Masz teraz kompletną, gotową do produkcji metodę **obracania stron TIFF w Javie** i ich wsadowego eksportu przy użyciu Aspose.Imaging. Podejście jest efektywne pamięciowo, łatwe do rozszerzenia i przydatne w wielu branżach.

### Kolejne kroki
- Eksperymentuj z innymi operacjami na stronach (np. skalowanie, konwersja kolorów).  
- Połącz tę procedurę z `ExecutorService` Javy, aby równolegle przetwarzać wiele plików TIFF.  
- Poznaj dodatkowe możliwości Aspose.Imaging, takie jak edycja metadanych czy konwersja formatów.

## Najczęściej zadawane pytania

**P: Jak radzić sobie z bardzo dużymi plikami TIFF?**  
O: Zwiększ rozmiar sterty JVM (`-Xmx2G` lub więcej) i korzystaj z `PageExportingAction`, aby przetwarzać strony po jednej, co utrzymuje niskie zużycie pamięci.

**P: Czy Aspose.Imaging obsługuje inne formaty obrazów?**  
O: Tak, obsługuje JPEG, PNG, BMP, GIF i wiele innych. Pełną listę znajdziesz w [dokumentacji](https://reference.aspose.com/imaging/java/).

**P: Czy istnieje wbudowana wielowątkowość dla przetwarzania wsadowego?**  
O: Aspose.Imaging nie zapewnia wewnętrznego wątkowania, ale możesz zorganizować równoległe przetwarzanie przy użyciu `ExecutorService` lub strumieni równoległych Javy.

**P: Jakie są ograniczenia wersji próbnej?**  
O: Wersja próbna dodaje znaki wodne i jest ograniczona czasowo. Aby uzyskać nieograniczone użycie, zdobądź licencję tymczasową lub pełną.

**P: Gdzie mogę uzyskać pomoc w razie problemów?**  
O: Odwiedź [forum wsparcia](https://forum.aspose.com/c/imaging/14) dla pomocy społeczności i oficjalnego wsparcia Aspose.

## Zasoby

- **Dokumentacja**: Szczegółowe przewodniki i odniesienia API na [stronie dokumentacji Aspose.Imaging dla Javy](https://reference.aspose.com/imaging/java/)  
- **Pobranie**: Najnowsze wydania dostępne pod adresem [Aspose.Imaging dla Javy – pobieranie](https://releases.aspose.com/imaging/java/)  
- **Zakup**: Uzyskaj licencję poprzez [stronę zakupu Aspose](https://purchase.aspose.com/buy)  
- **Bezpłatna wersja próbna**: Rozpocznij eksplorację funkcji z [bezpłatną wersją próbną](https://releases.aspose.com/imaging/java/)  
- **Licencja tymczasowa**: Zamów licencję tymczasową na [stronie licencji tymczasowej Aspose](https://purchase.aspose.com/temporary-license/)  
- **Wsparcie**: W razie pytań odwiedź [forum wsparcia](https://forum.aspose.com/c/imaging/14)

---

**Ostatnia aktualizacja:** 2026-12-12  
**Testowano z:** Aspose.Imaging 25.5 dla Javy  
**Autor:** Aspose

## Powiązane samouczki

- [Przetwarzanie wielostronicowego TIFF w Javie z Aspose.Imaging](/imaging/java/image-conversion-and-optimization/raster-image-frame-saving/)
- [Rozdzielanie klatek wielostronicowego TIFF z Aspose.Imaging dla Javy](/imaging/java/image-conversion-and-optimization/tiff-image-frame-splitting/)
- [Efektywne przetwarzanie klatek TIFF w Javie z Aspose.Imaging](/imaging/java/format-specific-operations/master-tiff-frame-processing-aspose-imaging-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
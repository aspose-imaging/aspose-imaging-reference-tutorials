---
date: '2026-12-12'
description: Μάθετε πώς να περιστρέψετε σελίδες TIFF σε Java και να τις εξάγετε μαζικά
  χρησιμοποιώντας το Aspose.Imaging. Οδηγός βήμα-βήμα που καλύπτει τη ρύθμιση, την
  περιστροφή σελίδων, την επεξεργασία με αποδοτική χρήση μνήμης και τις βέλτιστες
  πρακτικές.
keywords:
- rotate tiff pages java
- batch tiff processing java
- Aspose.Imaging Java
- multi‑page TIFF export
lastmod: '2026-12-12'
og_description: Μάθετε πώς να περιστρέψετε σελίδες TIFF σε Java και να τις εξάγετε
  μαζικά χρησιμοποιώντας το Aspose.Imaging. Οδηγός βήμα-βήμα που καλύπτει τη ρύθμιση,
  την περιστροφή σελίδων, την επεξεργασία με αποδοτική χρήση μνήμης και τις βέλτιστες
  πρακτικές.
og_image_alt: 'Developer guide: rotate TIFF pages in Java using Aspose.Imaging'
og_title: Πώς να περιστρέψετε σελίδες TIFF σε Java και να τις εξάγετε με το Aspose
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
title: Πώς να περιστρέψετε σελίδες TIFF σε Java και να τις εξάγετε με το Aspose
url: /el/java/batch-processing-multi-threading/batch-process-export-tiff-aspose-imaging-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να περιστρέψετε σελίδες TIFF σε Java και να εξάγετε με Aspose

### Εισαγωγή

Αν χρειάζεστε **περιστροφή σελίδων TIFF σε Java** και εξαγωγή του αποτελέσματος αποδοτικά, ειδικά όταν εργάζεστε με έγγραφα πολλαπλών σελίδων, αυτό το tutorial είναι για εσάς. Θα περάσουμε από ένα πραγματικό παράδειγμα που φορτώνει ένα TIFF, περιστρέφει κάθε σελίδα και αποθηκεύει ένα νέο αρχείο — όλα ενώ διατηρούμε τη χρήση μνήμης χαμηλή. Στο τέλος θα δείτε γιατί το Aspose.Imaging είναι η κορυφαία επιλογή για υψηλής απόδοσης επεξεργασία εικόνων σε έργα Java.

**Τι θα μάθετε**
- Προσθήκη του Aspose.Imaging σε έργο Java.  
- Χρήση του **PageExportingAction** για επεξεργασία αρχείων **πολλαπλών σελίδων TIFF**.  
- Αυτόματη περιστροφή κάθε σελίδας κατά 90°.  
- Εξαγωγή του batch‑processed TIFF χωρίς εξάντληση του heap της JVM.

## Γρήγορες απαντήσεις
Η κλάση `TiffImage` αντιπροσωπεύει μια εικόνα TIFF πολλαπλών σελίδων και παρέχει μεθόδους για φόρτωση, επεξεργασία και αποθήκευση σελίδων.

- **Ποια είναι η κύρια κλάση για τη διαχείριση TIFF;** `TiffImage` από το Aspose.Imaging.  
- **Πώς περιστρέφω κάθε σελίδα;** Υλοποιήστε ένα `PageExportingAction` και καλέστε `rotate(90)` στη σελίδα.  
- **Χρειάζομαι άδεια;** Μια άδεια αφαιρεί τα υδατογραφήματα και ξεκλειδώνει πλήρη λειτουργικότητα.  
- **Μπορώ να επεξεργαστώ μεγάλα αρχεία;** Ναι — χρησιμοποιήστε try‑with‑resources και προαιρετικά `System.gc()` για απελευθέρωση μνήμης.  
- **Υποστηρίζεται πολυνηματική εκτέλεση;** Δεν υποστηρίζεται άμεσα στο Aspose.Imaging, αλλά μπορείτε να παραλληλοποιήσετε σε επίπεδο αρχείου με τις εργαλειοθήκες σύγκλισης του Java.

## Πώς να περιστρέψετε σελίδες TIFF σε Java;
Φορτώστε το πηγαίο αρχείο TIFF, διαμορφώστε μια ενέργεια εξαγωγής σελίδας που περιστρέφει κάθε σελίδα κατά 90°, και στη συνέχεια αποθηκεύστε την τροποποιημένη εικόνα ως νέο TIFF. Αυτή η ροή εργασίας χωρίζεται σε δύο σαφή βήματα — φόρτωση και επεξεργασία — ώστε ο κώδικας να παραμένει σύντομος και εύκολος στην κατανόηση, ενώ η βιβλιοθήκη διαχειρίζεται τη ροή για να κρατά τη χρήση μνήμης χαμηλή.

### Βήμα 1: φόρτωση του πηγαίου αρχείου TIFF
Ορίστε τους καταλόγους εισόδου και εξόδου, στη συνέχεια δείξτε στο Aspose.Imaging το αρχείο που θέλετε να επεξεργαστείτε.

```java
String dataDir = "YOUR_DOCUMENT_DIRECTORY";
String fileName = "10MB_Tif.tif";
String inputFileName = Path.combine(dataDir, fileName);
```

### Βήμα 2: ρύθμιση μιας ενέργειας εξαγωγής σελίδας (περιστροφή αρχείου tiff)
Το `PageExportingAction` είναι μια κλάση του Aspose.Imaging που σας επιτρέπει να εκτελείτε προσαρμοσμένο κώδικα για κάθε σελίδα κατά την εξαγωγή. Δημιουργήστε ένα `PageExportingAction` που περιστρέφει κάθε σελίδα κατά 90 μοίρες. Η ενέργεια εκτελείται για κάθε σελίδα στο TIFF πολλαπλών σελίδων.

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

#### Γιατί είναι σημαντικό αυτό
- **PageExportingAction** παρέχει λεπτομερή έλεγχο σε κάθε σελίδα, ιδανικό για σενάρια TIFF πολλαπλών σελίδων.  
- Η ρητή κλήση `System.gc()` βοηθά στη διατήρηση χαμηλής χρήσης μνήμης όταν επεξεργάζεστε πολύ μεγάλα αρχεία.

### Βήμα 3: εκτέλεση και επαλήθευση
Εκτελέστε το πρόγραμμα. Μετά το τέλος, θα βρείτε το `ExportTiffBatchMode_output.tif` στον φάκελο εξόδου, με κάθε σελίδα περιστραμμένη όπως ορίστηκε.

## Τι είναι το Aspose.Imaging για Java;

Το Aspose.Imaging για Java είναι μια ολοκληρωμένη βιβλιοθήκη επεξεργασίας εικόνας που υποστηρίζει **πάνω από 100 μορφές εικόνας**, συμπεριλαμβανομένων των TIFF πολλαπλών σελίδων, JPEG, PNG, BMP και GIF. Μπορεί να χειριστεί αρχεία TIFF με έως **500 σελίδες** χωρίς να φορτώνει ολόκληρο το έγγραφο στη μνήμη, χάρη στη μηχανή ροής επεξεργασίας του.

## Γιατί να χρησιμοποιήσετε το Aspose.Imaging για batch επεξεργασία TIFF;
- **Πλήρης υποστήριξη μορφών** – Διαχειρίζεται TIFF πολλαπλών σελίδων, JPEG, PNG, BMP και άλλα.  
- **Αποδοτική μνήμη** – Η φόρτωση με ροή και η επεξεργασία σελίδα‑με‑σελίδα μειώνουν την πίεση στο heap· ένα TIFF 300 σελίδων καταναλώνει λιγότερο από 150 MB RAM.  
- **Πλούσιο API** – Ενσωματωμένες ενέργειες όπως `PageExportingAction` σας επιτρέπουν να ενσωματώσετε προσαρμοστική λογική χωρίς να γράψετε boilerplate κώδικα.  

## Προαπαιτούμενα
- **Aspose.Imaging για Java** (διαθέσιμο μέσω Maven, Gradle ή άμεσης λήψης).  
- **JDK 8+** εγκατεστημένο και ρυθμισμένο.  
- Βασική εξοικείωση με τη σύνταξη Java και τα εργαλεία κατασκευής έργων.

## Ρύθμιση του Aspose.Imaging για Java

Παρακάτω είναι οι τρεις υποστηριζόμενοι τρόποι προσθήκης της βιβλιοθήκης στο έργο σας.

### Maven
Προσθέστε την ακόλουθη εξάρτηση στο αρχείο `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-imaging</artifactId>
    <version>25.5</version>
</dependency>
```

### Gradle
Συμπεριλάβετε αυτή τη γραμμή στο αρχείο `build.gradle`:

```gradle
compile(group: 'com.aspose', name: 'aspose-imaging', version: '25.5')
```

### Άμεση λήψη
Μπορείτε επίσης να κατεβάσετε το πιο πρόσφατο JAR από [Aspose.Imaging for Java releases](https://releases.aspose.com/imaging/java/).

#### Απόκτηση άδειας
Για να ξεκλειδώσετε όλες τις δυνατότητες, αποκτήστε άδεια:
- **Δωρεάν δοκιμή** – Εξερευνήστε χωρίς περιορισμούς για σύντομο χρονικό διάστημα.  
- **Προσωρινή άδεια** – Ιδανική για βραχυπρόθεσμα έργα.  
- **Πλήρης αγορά** – Συνιστάται για παραγωγική χρήση.

#### Βασική αρχικοποίηση
Φορτώστε την άδειά σας κατά την εκκίνηση της εφαρμογής:

```java
// Load the license if available
License license = new License();
license.setLicense("path_to_your_license_file.lic");
```

## Προσαρμοσμένες ενέργειες εξαγωγής σελίδας
Αν χρειάζεστε πιο σύνθετη επεξεργασία (π.χ. εφαρμογή φίλτρων, αλλαγή ανάλυσης), επεκτείνετε την κλάση `PageExportingAction` με τη δική σας λογική. Αυτή η ευελιξία καθιστά τη λύση επεκτάσιμη για πολύπλοκες αλυσίδες επεξεργασίας.

## Πρακτικές εφαρμογές

| Σενάριο | Πώς βοηθά η batch εξαγωγή |
|----------|----------------------------|
| **Ιατρική απεικόνιση** | Περιστροφή και εξαγωγή TIFF πολλαπλών σελίδων προερχόμενων από DICOM για περαιτέρω ανάλυση. |
| **Αρχειοθέτηση** | Μετατροπή μεγάλων συλλογών σαρωμένων εγγράφων σε ομοιόμορφα προσανατολισμένα TIFF. |
| **Υπηρεσίες εκτύπωσης** | Προετοιμασία υψηλής ανάλυσης TIFF για εκτυπωτές μεγάλου φορμά, εξασφαλίζοντας σωστό προσανατολισμό σελίδας. |

## Σκέψεις για την απόδοση
- **Συλλογή απορριμμάτων** – Καλέστε `System.gc()` μόνο όταν είναι απαραίτητο· η υπερβολική χρήση μπορεί να μειώσει την απόδοση.  
- **Διαχείριση πόρων** – Το μπλοκ try‑with‑resources εγγυάται ότι οι χειριστές αρχείων απελευθερώνονται άμεσα.  
- **Heap JVM** – Για πολύ μεγάλα αρχεία, αυξήστε το μέγεθος heap (`-Xmx2G` ή μεγαλύτερο) για να αποφύγετε `OutOfMemoryError`.

## Συμπέρασμα
Τώρα έχετε μια πλήρη, έτοιμη για παραγωγή μέθοδο **περιστροφής σελίδων TIFF σε Java** και εξαγωγής τους σε batch χρησιμοποιώντας το Aspose.Imaging. Η προσέγγιση είναι αποδοτική στη μνήμη, εύκολη στην επέκταση και κατάλληλη για ένα ευρύ φάσμα βιομηχανιών.

### Επόμενα βήματα
- Πειραματιστείτε με άλλες λειτουργίες σελίδας (π.χ. κλιμάκωση, μετατροπή χρώματος).  
- Συνδυάστε αυτή τη ρουτίνα με το `ExecutorService` της Java για παράλληλη επεξεργασία πολλαπλών αρχείων TIFF.  
- Εξερευνήστε πρόσθετες δυνατότητες του Aspose.Imaging όπως επεξεργασία μεταδεδομένων ή μετατροπή μορφών.

## Συχνές ερωτήσεις

**Ε: Πώς διαχειρίζομαι πολύ μεγάλα αρχεία TIFF;**  
Α: Αυξήστε το μέγεθος heap της JVM (`-Xmx2G` ή περισσότερο) και βασιστείτε στο `PageExportingAction` για επεξεργασία σελίδα‑με‑σελίδα, που διατηρεί τη χρήση μνήμης χαμηλή.

**Ε: Μπορεί το Aspose.Imaging να επεξεργαστεί άλλες μορφές εικόνας;**  
Α: Ναι, υποστηρίζει JPEG, PNG, BMP, GIF και πολλές άλλες. Δείτε την πλήρη λίστα στην [τεκμηρίωση](https://reference.aspose.com/imaging/java/).

**Ε: Υπάρχει ενσωματωμένη πολυνηματική επεξεργασία για batch;**  
Α: Το Aspose.Imaging δεν παρέχει εσωτερικό threading, αλλά μπορείτε να οργανώσετε παράλληλη επεξεργασία με το `ExecutorService` της Java ή parallel streams.

**Ε: Ποιους περιορισμούς έχει η δωρεάν δοκιμή;**  
Α: Η έκδοση δοκιμής προσθέτει υδατογραφήματα και είναι περιορισμένη χρονικά. Για απεριόριστη χρήση, αποκτήστε προσωρινή ή πλήρη άδεια.

**Ε: Πού μπορώ να λάβω βοήθεια αν αντιμετωπίσω προβλήματα;**  
Α: Επισκεφθείτε το [φόρουμ υποστήριξης](https://forum.aspose.com/c/imaging/14) για βοήθεια από την κοινότητα και την επίσημη υποστήριξη του Aspose.

## Πόροι

- **Τεκμηρίωση**: Λεπτομερείς οδηγίες και αναφορές API στο [Aspose.Imaging for Java documentation](https://reference.aspose.com/imaging/java/)
- **Λήψη**: Τα πιο πρόσφατα releases διαθέσιμα στο [Aspose.Imaging for Java downloads](https://releases.aspose.com/imaging/java/)
- **Αγορά**: Αποκτήστε άδεια μέσω της [σελίδας αγοράς του Aspose](https://purchase.aspose.com/buy)
- **Δωρεάν δοκιμή**: Ξεκινήστε να εξερευνάτε τις δυνατότητες με την [δωρεάν έκδοση δοκιμής](https://releases.aspose.com/imaging/java/)
- **Προσωρινή άδεια**: Αιτηθείτε προσωρινή άδεια μέσω της [σελίδας προσωρινής άδειας του Aspose](https://purchase.aspose.com/temporary-license/)
- **Υποστήριξη**: Για οποιεσδήποτε ερωτήσεις, επισκεφθείτε το [φόρουμ υποστήριξης](https://forum.aspose.com/c/imaging/14)

---

**Τελευταία ενημέρωση:** 2026-12-12  
**Δοκιμασμένο με:** Aspose.Imaging 25.5 for Java  
**Συγγραφέας:** Aspose

## Σχετικά Tutorials

- [Process multi-page tiff java with Aspose.Imaging](/imaging/java/image-conversion-and-optimization/raster-image-frame-saving/)
- [Split Multi Page TIFF Frames with Aspose.Imaging for Java](/imaging/java/image-conversion-and-optimization/tiff-image-frame-splitting/)
- [Efficient TIFF Frame Processing in Java with Aspose.Imaging](/imaging/java/format-specific-operations/master-tiff-frame-processing-aspose-imaging-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
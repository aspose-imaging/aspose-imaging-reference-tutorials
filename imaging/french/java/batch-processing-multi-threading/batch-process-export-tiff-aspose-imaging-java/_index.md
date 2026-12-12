---
date: '2026-12-12'
description: Apprenez à faire pivoter les pages TIFF en Java et à les exporter en
  lot à l’aide d’Aspose.Imaging. Guide étape par étape couvrant la configuration,
  la rotation des pages, le traitement efficace en mémoire et les meilleures pratiques.
keywords:
- rotate tiff pages java
- batch tiff processing java
- Aspose.Imaging Java
- multi‑page TIFF export
lastmod: '2026-12-12'
og_description: Apprenez à faire pivoter les pages TIFF en Java et à les exporter
  en lot à l’aide d’Aspose.Imaging. Guide étape par étape couvrant la configuration,
  la rotation des pages, le traitement efficace en mémoire et les meilleures pratiques.
og_image_alt: 'Developer guide: rotate TIFF pages in Java using Aspose.Imaging'
og_title: Comment faire pivoter les pages TIFF en Java et les exporter avec Aspose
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
title: Comment faire pivoter les pages TIFF en Java et les exporter avec Aspose
url: /fr/java/batch-processing-multi-threading/batch-process-export-tiff-aspose-imaging-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment faire pivoter les pages TIFF en Java et les exporter avec Aspose

### Introduction

Si vous devez **faire pivoter les pages TIFF en Java** et exporter le résultat de manière efficace, en particulier lors du traitement de documents multi‑pages, ce tutoriel est fait pour vous. Nous parcourrons un exemple concret qui charge un TIFF, fait pivoter chaque page et enregistre un nouveau fichier — tout en maintenant une faible consommation de mémoire. À la fin, vous comprendrez pourquoi Aspose.Imaging est un choix de premier plan pour la gestion d'images haute performance dans les projets Java.

**Ce que vous apprendrez**
- Ajouter Aspose.Imaging à un projet Java.  
- Utiliser **PageExportingAction** pour traiter des fichiers **TIFF multi‑pages**.  
- Faire pivoter chaque page de 90° automatiquement.  
- Exporter le TIFF traité par lots sans épuiser le tas JVM.

## Réponses rapides
La classe `TiffImage` représente une image TIFF multi‑pages et fournit des méthodes pour charger, modifier et enregistrer les pages.

- **Quelle est la classe principale pour la gestion des TIFF ?** `TiffImage` d'Aspose.Imaging.  
- **Comment faire pivoter chaque page ?** Implémentez un `PageExportingAction` et appelez `rotate(90)` sur la page.  
- **Ai-je besoin d'une licence ?** Une licence supprime les filigranes et débloque toutes les fonctionnalités.  
- **Puis-je traiter de gros fichiers ?** Oui — utilisez try‑with‑resources et, éventuellement, `System.gc()` pour libérer la mémoire.  
- **Le multithreading est‑il pris en charge ?** Pas directement dans Aspose.Imaging, mais vous pouvez paralléliser au niveau du fichier avec les utilitaires de concurrence Java.

## Comment faire pivoter les pages TIFF en Java ?
Chargez le fichier TIFF source, configurez une action d'exportation de page qui fait pivoter chaque page de 90°, puis enregistrez l'image modifiée en tant que nouveau TIFF. Ce flux de travail est divisé en deux étapes claires — chargement et traitement — afin que le code reste concis et facile à comprendre, tandis que la bibliothèque gère le streaming pour maintenir une faible consommation de mémoire.

### Étape 1 : charger le fichier TIFF source
Définissez les répertoires d'entrée et de sortie, puis indiquez à Aspose.Imaging le fichier que vous souhaitez traiter.

```java
String dataDir = "YOUR_DOCUMENT_DIRECTORY";
String fileName = "10MB_Tif.tif";
String inputFileName = Path.combine(dataDir, fileName);
```

### Étape 2 : configurer une action d'exportation de page (rotation du fichier TIFF)
PageExportingAction est une classe d'Aspose.Imaging qui vous permet d'exécuter du code personnalisé pour chaque page lors de l'exportation. Créez un `PageExportingAction` qui fait pivoter chaque page de 90 degrés. L'action s'exécute pour chaque page du TIFF multi‑pages.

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

#### Pourquoi c'est important
- **PageExportingAction** offre un contrôle granulaire sur chaque page, idéal pour les scénarios de TIFF multi‑pages.  
- L'appel explicite à `System.gc()` aide à maintenir une faible consommation de mémoire lors du traitement de fichiers très volumineux.

### Étape 3 : exécuter et vérifier
Exécutez le programme. Une fois terminé, vous trouverez `ExportTiffBatchMode_output.tif` dans votre dossier de sortie, chaque page étant pivotée comme spécifié.

## Qu'est-ce qu'Aspose.Imaging pour Java ?
Aspose.Imaging pour Java est une bibliothèque complète de traitement d'images qui prend en charge **plus de 100 formats d'image**, y compris les TIFF multi‑pages, JPEG, PNG, BMP et GIF. Elle peut gérer des fichiers TIFF contenant jusqu'à **500 pages** sans charger l'intégralité du document en mémoire, grâce à son moteur de traitement en flux.

## Pourquoi utiliser Aspose.Imaging pour le traitement par lots de TIFF ?
- **Prise en charge complète des formats** – Gère les TIFF multi‑pages, JPEG, PNG, BMP et plus encore.  
- **Efficacité mémoire** – Le chargement en flux et le traitement page par page réduisent la pression sur le tas ; un TIFF de 300 pages consomme moins de 150 Mo de RAM.  
- **API riche** – Les actions intégrées comme `PageExportingAction` vous permettent d'injecter une logique personnalisée sans écrire de code boilerplate.

## Prérequis
- **Aspose.Imaging pour Java** (disponible via Maven, Gradle ou téléchargement direct).  
- **JDK 8+** installé et configuré.  
- Familiarité de base avec la syntaxe Java et les outils de construction de projet.

## Configuration d'Aspose.Imaging pour Java
Voici les trois méthodes prises en charge pour ajouter la bibliothèque à votre projet.

### Maven
Ajoutez la dépendance suivante à votre fichier `pom.xml` :

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-imaging</artifactId>
    <version>25.5</version>
</dependency>
```

### Gradle
Incluez cette ligne dans votre fichier `build.gradle` :

```gradle
compile(group: 'com.aspose', name: 'aspose-imaging', version: '25.5')
```

### Direct download
Vous pouvez également télécharger le dernier JAR depuis [Aspose.Imaging for Java releases](https://releases.aspose.com/imaging/java/).

#### Acquisition de licence
Pour débloquer toutes les fonctionnalités, obtenez une licence :
- **Essai gratuit** – Explorez sans limites pendant une courte période.  
- **Licence temporaire** – Idéale pour les projets à court terme.  
- **Achat complet** – Recommandé pour une utilisation en production.

#### Initialisation de base
Chargez votre licence au démarrage de l'application :

```java
// Load the license if available
License license = new License();
license.setLicense("path_to_your_license_file.lic");
```

## Actions d'exportation de page personnalisées
Si vous avez besoin d'un traitement plus sophistiqué (par ex., appliquer des filtres, changer la résolution), étendez la classe `PageExportingAction` avec votre propre logique. Cette flexibilité rend la solution évolutive pour des pipelines complexes.

## Applications pratiques

| Scénario | Comment l'exportation par lots aide |
|----------|--------------------------------------|
| **Imagerie médicale** | Faire pivoter et exporter des TIFF dérivés de DICOM multi‑pages pour l'analyse en aval. |
| **Archivage** | Convertir de grandes collections de documents numérisés en TIFF uniformément orientés. |
| **Services d'impression** | Préparer des TIFF haute résolution pour les imprimantes grand format en assurant la bonne orientation des pages. |

## Considérations de performance
- **Collecte des déchets** – Appelez `System.gc()` uniquement lorsque c'est nécessaire ; un usage excessif peut dégrader les performances.  
- **Gestion des ressources** – Le bloc try‑with‑resources garantit que les descripteurs de fichiers sont libérés rapidement.  
- **Tas JVM** – Pour des fichiers très volumineux, augmentez la taille du tas (`-Xmx2G` ou plus) afin d'éviter `OutOfMemoryError`.

## Conclusion
Vous disposez maintenant d'une méthode complète, prête pour la production, pour **faire pivoter les pages TIFF en Java** et les exporter par lots à l'aide d'Aspose.Imaging. Cette approche est efficace en mémoire, facile à étendre et adaptée à un large éventail de secteurs.

### Prochaines étapes
- Expérimentez d'autres opérations de page (par ex., mise à l'échelle, conversion de couleur).  
- Combinez cette routine avec le `ExecutorService` de Java pour traiter plusieurs fichiers TIFF en parallèle.  
- Explorez d'autres capacités d'Aspose.Imaging comme l'édition des métadonnées ou la conversion de format.

## Questions fréquemment posées

**Q : Comment gérer des fichiers TIFF très volumineux ?**  
R : Augmentez la taille du tas JVM (`-Xmx2G` ou plus) et comptez sur le `PageExportingAction` pour traiter les pages une à une, ce qui maintient une faible consommation de mémoire.

**Q : Aspose.Imaging peut‑il traiter d'autres formats d'image ?**  
R : Oui, il prend en charge JPEG, PNG, BMP, GIF et bien d'autres. Consultez la liste complète dans la [documentation](https://reference.aspose.com/imaging/java/).

**Q : Existe‑t‑il un multithreading intégré pour le traitement par lots ?**  
R : Aspose.Imaging ne fournit pas de threading interne, mais vous pouvez orchestrer le traitement parallèle avec le `ExecutorService` de Java ou les flux parallèles.

**Q : Quelles sont les limitations de l'essai gratuit ?**  
R : La version d'essai ajoute des filigranes et est limitée dans le temps. Pour une utilisation sans restriction, obtenez une licence temporaire ou complète.

**Q : Où puis‑je obtenir de l'aide en cas de problème ?**  
R : Consultez le [forum d'assistance](https://forum.aspose.com/c/imaging/14) pour l'aide de la communauté et le support officiel d'Aspose.

## Ressources

- **Documentation** : Guides détaillés et références API sur [Aspose.Imaging for Java documentation](https://reference.aspose.com/imaging/java/)
- **Téléchargement** : Dernières versions disponibles sur [Aspose.Imaging for Java downloads](https://releases.aspose.com/imaging/java/)
- **Achat** : Obtenez une licence via la [page d'achat d'Aspose](https://purchase.aspose.com/buy)
- **Essai gratuit** : Commencez à explorer les fonctionnalités avec la [version d'essai gratuite](https://releases.aspose.com/imaging/java/)
- **Licence temporaire** : Demandez une licence temporaire via la [page de licence temporaire d'Aspose](https://purchase.aspose.com/temporary-license/)
- **Support** : Pour toute question, consultez le [forum d'assistance](https://forum.aspose.com/c/imaging/14)

---

**Dernière mise à jour :** 2026-12-12  
**Testé avec :** Aspose.Imaging 25.5 for Java  
**Auteur :** Aspose

## Tutoriels associés

- [Traiter le TIFF multi‑pages Java avec Aspose.Imaging](/imaging/java/image-conversion-and-optimization/raster-image-frame-saving/)
- [Diviser les cadres TIFF multi‑pages avec Aspose.Imaging pour Java](/imaging/java/image-conversion-and-optimization/tiff-image-frame-splitting/)
- [Traitement efficace des cadres TIFF en Java avec Aspose.Imaging](/imaging/java/format-specific-operations/master-tiff-frame-processing-aspose-imaging-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
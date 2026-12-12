---
date: '2026-12-12'
description: Aprenda a girar páginas TIFF em Java e exportá‑las em lote usando Aspose.Imaging.
  Guia passo a passo que cobre a configuração, rotação de páginas, processamento eficiente
  em memória e boas práticas.
keywords:
- rotate tiff pages java
- batch tiff processing java
- Aspose.Imaging Java
- multi‑page TIFF export
lastmod: '2026-12-12'
og_description: Aprenda a girar páginas TIFF em Java e exportá‑las em lote usando
  Aspose.Imaging. Guia passo a passo que cobre a configuração, rotação de páginas,
  processamento eficiente em memória e boas práticas.
og_image_alt: 'Developer guide: rotate TIFF pages in Java using Aspose.Imaging'
og_title: Como girar páginas TIFF em Java e exportar com Aspose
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
title: Como girar páginas TIFF em Java e exportar com Aspose
url: /pt/java/batch-processing-multi-threading/batch-process-export-tiff-aspose-imaging-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como girar páginas TIFF em Java e exportar com Aspose

### Introdução

Se você precisa **girar páginas TIFF em Java** e exportar o resultado de forma eficiente, especialmente ao trabalhar com documentos de várias páginas, este tutorial é para você. Vamos percorrer um exemplo real que carrega um TIFF, gira cada página e salva um novo arquivo — tudo mantendo o uso de memória baixo. Ao final, você verá por que o Aspose.Imaging é a escolha principal para manipulação de imagens de alto desempenho em projetos Java.

**O que você aprenderá**
- Adicionar Aspose.Imaging a um projeto Java.  
- Usar **PageExportingAction** para processar arquivos **TIFF de múltiplas páginas**.  
- Girar automaticamente cada página em 90°.  
- Exportar o TIFF processado em lote sem esgotar o heap da JVM.

## Respostas rápidas
A classe `TiffImage` representa uma imagem TIFF de múltiplas páginas e fornece métodos para carregar, editar e salvar páginas.

- **Qual é a classe principal para manipulação de TIFF?** `TiffImage` do Aspose.Imaging.  
- **Como giro cada página?** Implemente um `PageExportingAction` e chame `rotate(90)` na página.  
- **Preciso de licença?** Uma licença remove marcas d'água e desbloqueia todas as funcionalidades.  
- **Posso processar arquivos grandes?** Sim — use try‑with‑resources e, opcionalmente, `System.gc()` para liberar memória.  
- **O multi‑threading é suportado?** Não diretamente no Aspose.Imaging, mas você pode paralelizar ao nível de arquivo usando as utilidades de concorrência do Java.

## Como girar páginas TIFF em Java?
Carregue o arquivo TIFF de origem, configure uma ação de exportação de página que gira cada página em 90°, e então salve a imagem modificada como um novo TIFF. Esse fluxo de trabalho é dividido em duas etapas claras — carregamento e processamento — para que o código permaneça conciso e fácil de entender, enquanto a biblioteca cuida do streaming para manter o uso de memória baixo.

### Etapa 1: carregar o arquivo TIFF de origem
Defina os diretórios de entrada e saída e, em seguida, aponte o Aspose.Imaging para o arquivo que deseja processar.

```java
String dataDir = "YOUR_DOCUMENT_DIRECTORY";
String fileName = "10MB_Tif.tif";
String inputFileName = Path.combine(dataDir, fileName);
```

### Etapa 2: configurar uma ação de exportação de página (rotação de arquivo TIFF)
PageExportingAction é uma classe do Aspose.Imaging que permite executar código personalizado para cada página durante a exportação. Crie um `PageExportingAction` que gira cada página em 90 graus. A ação é executada para cada página do TIFF de múltiplas páginas.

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

#### Por que isso importa
- **PageExportingAction** oferece controle granular sobre cada página, ideal para cenários de TIFF de múltiplas páginas.  
- A chamada explícita a `System.gc()` ajuda a manter o uso de memória baixo ao processar arquivos muito grandes.

### Etapa 3: executar e verificar
Execute o programa. Ao terminar, você encontrará `ExportTiffBatchMode_output.tif` na sua pasta de saída, com todas as páginas giradas conforme especificado.

## O que é Aspose.Imaging para Java?

Aspose.Imaging para Java é uma biblioteca completa de processamento de imagens que suporta **mais de 100 formatos de imagem**, incluindo TIFF de múltiplas páginas, JPEG, PNG, BMP e GIF. Ela pode lidar com arquivos TIFF com até **500 páginas** sem carregar todo o documento na memória, graças ao seu mecanismo de processamento em streaming.

## Por que usar Aspose.Imaging para processamento em lote de TIFF?
- **Suporte total a formatos** – Manipula TIFF de múltiplas páginas, JPEG, PNG, BMP e muito mais.  
- **Eficiente em memória** – Carregamento em streaming e processamento página a página reduzem a pressão sobre o heap; um TIFF de 300 páginas consome menos de 150 MB de RAM.  
- **API rica** – Ações integradas como `PageExportingAction` permitem injetar lógica personalizada sem escrever código boilerplate.  

## Pré-requisitos
- **Aspose.Imaging para Java** (disponível via Maven, Gradle ou download direto).  
- **JDK 8+** instalado e configurado.  
- Familiaridade básica com a sintaxe Java e ferramentas de build de projetos.

## Configurando Aspose.Imaging para Java

A seguir estão as três formas suportadas de adicionar a biblioteca ao seu projeto.

### Maven
Adicione a dependência a seguir ao seu arquivo `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-imaging</artifactId>
    <version>25.5</version>
</dependency>
```

### Gradle
Inclua esta linha no seu arquivo `build.gradle`:

```gradle
compile(group: 'com.aspose', name: 'aspose-imaging', version: '25.5')
```

### Download direto
Você também pode obter o JAR mais recente em [Aspose.Imaging for Java releases](https://releases.aspose.com/imaging/java/).

#### Aquisição de licença
Para desbloquear todos os recursos, obtenha uma licença:
- **Teste gratuito** – Explore sem limites por um curto período.  
- **Licença temporária** – Ideal para projetos de curto prazo.  
- **Compra completa** – Recomendada para uso em produção.

#### Inicialização básica
Carregue sua licença na inicialização da aplicação:

```java
// Load the license if available
License license = new License();
license.setLicense("path_to_your_license_file.lic");
```

## Ações personalizadas de exportação de página
Se precisar de processamento mais sofisticado (por exemplo, aplicar filtros, mudar resolução), estenda a classe `PageExportingAction` com sua própria lógica. Essa flexibilidade torna a solução escalável para pipelines complexos.

## Aplicações práticas

| Cenário | Como a exportação em lote ajuda |
|----------|---------------------------------|
| **Imagem médica** | Gira e exporta TIFFs derivados de DICOM de múltiplas páginas para análise posterior. |
| **Arquivamento** | Converte grandes coleções de documentos escaneados em TIFFs uniformemente orientados. |
| **Serviços de impressão** | Prepara TIFFs de alta resolução para impressoras de grande formato, garantindo a orientação correta das páginas. |

## Considerações de desempenho
- **Coleta de lixo** – Chame `System.gc()` somente quando necessário; uso excessivo pode degradar o desempenho.  
- **Gerenciamento de recursos** – O bloco try‑with‑resources garante que os manipuladores de arquivos sejam liberados prontamente.  
- **Heap da JVM** – Para arquivos muito grandes, aumente o tamanho do heap (`-Xmx2G` ou superior) para evitar `OutOfMemoryError`.

## Conclusão
Agora você tem um método completo e pronto para produção de **girar páginas TIFF em Java** e exportá‑las em lote usando Aspose.Imaging. A abordagem é eficiente em memória, fácil de estender e adequada para uma ampla gama de indústrias.

### Próximos passos
- Experimente outras operações de página (por exemplo, redimensionamento, conversão de cores).  
- Combine esta rotina com o `ExecutorService` do Java para processar múltiplos arquivos TIFF em paralelo.  
- Explore recursos adicionais do Aspose.Imaging, como edição de metadados ou conversão de formatos.

## Perguntas frequentes

**Q: Como lidar com arquivos TIFF muito grandes?**  
A: Aumente o tamanho do heap da JVM (`-Xmx2G` ou mais) e confie no `PageExportingAction` para processar as páginas uma a uma, mantendo o uso de memória baixo.

**Q: O Aspose.Imaging pode processar outros formatos de imagem?**  
A: Sim, ele suporta JPEG, PNG, BMP, GIF e muitos outros. Consulte a lista completa na [documentação](https://reference.aspose.com/imaging/java/).

**Q: Existe suporte interno a multi‑threading para processamento em lote?**  
A: O Aspose.Imaging não fornece threading interno, mas você pode orquestrar o processamento paralelo com o `ExecutorService` do Java ou streams paralelos.

**Q: Quais são as limitações da versão de teste gratuito?**  
A: A versão de teste adiciona marcas d'água e tem tempo limitado. Para uso irrestrito, obtenha uma licença temporária ou completa.

**Q: Onde obter ajuda se surgirem problemas?**  
A: Visite o [forum de suporte](https://forum.aspose.com/c/imaging/14) para assistência da comunidade e suporte oficial da Aspose.

## Recursos

- **Documentação**: Guias detalhados e referências de API em [Aspose.Imaging for Java documentation](https://reference.aspose.com/imaging/java/)
- **Download**: Últimas versões disponíveis em [Aspose.Imaging for Java downloads](https://releases.aspose.com/imaging/java/)
- **Compra**: Adquira uma licença através da [página de compra da Aspose](https://purchase.aspose.com/buy)
- **Teste gratuito**: Comece a explorar recursos com a [versão de teste gratuito](https://releases.aspose.com/imaging/java/)
- **Licença temporária**: Solicite uma licença temporária via [página de licença temporária da Aspose](https://purchase.aspose.com/temporary-license/)
- **Suporte**: Para quaisquer dúvidas, visite o [forum de suporte](https://forum.aspose.com/c/imaging/14)

---

**Última atualização:** 2026-12-12  
**Testado com:** Aspose.Imaging 25.5 para Java  
**Autor:** Aspose

## Tutoriais relacionados

- [Processar TIFF de múltiplas páginas java com Aspose.Imaging](/imaging/java/image-conversion-and-optimization/raster-image-frame-saving/)
- [Dividir quadros de TIFF de múltiplas páginas com Aspose.Imaging para Java](/imaging/java/image-conversion-and-optimization/tiff-image-frame-splitting/)
- [Processamento eficiente de quadros TIFF em Java com Aspose.Imaging](/imaging/java/format-specific-operations/master-tiff-frame-processing-aspose-imaging-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}
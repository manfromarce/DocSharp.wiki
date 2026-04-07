## Render DOCX to PDF / images / XPS / SVG

DocSharp provides a renderer that uses QuestPDF in the [DocSharp.Renderer](https://www.nuget.org/packages/DocSharp.Renderer) package. The renderer has various methods depending on the output format, and exposes the following options:

- `ImageConverter`: works as in other converters and allows preserving unsupported image formats
- `PdfSettings`: a `QuestPDF.Infrastructure.DocumentSettings` object (see QuestPDF docs for available settings)
- `PdfMetadata`: a `QuestPDF.Infrastructure.DocumentMetadata` object (see QuestPDF docs for metadata fields)

### Save as PDF

Render DOCX file to PDF file: 

```cs
// Set custom PDF settings if desired
var settings = QuestPDF.Infrastructure.DocumentSettings.Default;
settings.PDFA_Conformance = QuestPDF.Infrastructure.PDFA_Conformance.PDFA_3A;
// Set custom metadata if desired
var metadata = QuestPDF.Infrastructure.DocumentMetadata.Default;
metadata.Author = "Author name";

var renderer = new DocxRenderer()
{
	ImageConverter = new ImageSharpConverter(),
	// PdfSettings and PdfMetadata are QuestPDF types — configure as needed
	PdfSettings = settings,
	PdfMetadata = metadata
};
renderer.SaveAsPdf("input.docx", "output.pdf");
```

Render in-memory WordprocessingDocument object to PDF: 

```cs
using (var wordDocument = /* obtain WordprocessingDocument */)
{
	var renderer = new DocxRenderer() { ImageConverter = new ImageSharpConverter() };
	renderer.SaveAsPdf(wordDocument, "output.pdf");
}
```

Render DOCX stream to PDF: 

```cs
var renderer = new DocxRenderer()
{
	ImageConverter = new ImageSharpConverter(),
};
renderer.SaveAsPdf(inputDocxStream, "output.pdf");
```

Render DOCX bytes to PDF: 

```cs
var renderer = new DocxRenderer()
{
	ImageConverter = new ImageSharpConverter(),
};
renderer.SaveAsPdf(docxByteArray, "output.pdf");
```

### Render to raster images

Export all pages to PNG: 

```cs
var renderer = new DocxRenderer() { ImageConverter = new SystemDrawingConverter() };
// exports all pages as PNG files into the folder with the given filename prefix
renderer.SaveAllPagesAsPng("input.docx", "output-folder", "document-name");
```

Export all pages to JPEG: 

```cs
var renderer = new DocxRenderer() { ImageConverter = new SystemDrawingConverter() };
// exports all pages as JPG files into the folder with the given filename prefix
renderer.SaveAllPagesAsJpeg("input.docx", "output-folder", "document-name");
```

Export specific page to PNG: 

```cs
int pageNumber = 1;  // Must be between 1 and pages count
var renderer = new DocxRenderer() { ImageConverter = new SystemDrawingConverter() };
renderer.SaveAllPagesAsPng(pageNumber, "input.docx", "output.png"); // streams are also supported
```

Get all pages as IEnumerable of PNG bytes: 

```cs
var renderer = new DocxRenderer() { ImageConverter = new ImageSharpConverter() };
var pages = renderer.GetAllPagesAsPng("input.docx"); // streams are also supported
```

### Save as SVG

Export all pages to SVG: 

```cs
var renderer = new DocxRenderer() { ImageConverter = new SystemDrawingConverter() };
// exports all pages as SVG files into the folder with the given filename prefix
renderer.SaveAllPagesAsPng("input.docx", "output-folder", "document-name");
```

Export specific page to SVG: 

```cs
var renderer = new DocxRenderer() { ImageConverter = new ImageSharpConverter() };
// save first page as SVG (the page number must be between 1 and pages count)
renderer.SaveAsSvg(1, "input.docx", "output-page1.svg"); // streams are also supported
```

Get all pages as IEnumerable of SVG strings: 

```cs
var renderer = new DocxRenderer() { ImageConverter = new ImageSharpConverter() };
var pages = renderer.GetAllPagesAsSvg("input.docx"); // streams are also supported
```

### Save as XPS

XPS (XML Paper Specification) is a fixed document format alternative to PDF.  

The following code exports all pages to a single XPS document: 

```cs
var renderer = new DocxRenderer() { ImageConverter = new SystemDrawingConverter() };
renderer.SaveAsXps("input.docx", "output.xps"); // streams are also supported
```

Please note that QuestPDF only supports XPS export on Windows.

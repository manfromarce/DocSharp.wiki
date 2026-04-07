## DOCX to RTF

1. Install the [DocSharp.Docx](https://www.nuget.org/packages/DocSharp.Docx) package from NuGet

2. Use the following code:

```cs
var converter = new DocxToRtfConverter();
converter.Convert(inputFile, outputFile); // file paths or streams; inputFile may also be a WordprocessingDocument object
```

To customize the default font and paragraph formatting in case they are not specified in the document, you can access the `DefaultSettings` property:

```cs
converter.DefaultSettings.FontName = "Calibri"; 
converter.DefaultSettings.FontSize = 11; // In points (default is 12)
converter.DefaultSettings.SpaceAfterParagraph = 0; // In points (default is 8)
converter.DefaultSettings.LineSpacing = 1; // In lines (default is 1.15)
```

### DOCX to RTF string

To produce an RTF string rather than directly saving to a file path or stream:  

```cs
var converter = new DocxToRtfConverter();
string rtf = converter.ConvertToString(inputFile);
```

## DOCX to Markdown

1. Install the [DocSharp.Docx](https://www.nuget.org/packages/DocSharp.Docx) package from NuGet

2. Use the following code:  

```cs
var converter = new DocxToMarkdownConverter();
converter.Convert(inputFile, outputFile); // file paths or streams; inputFile may also be a WordprocessingDocument object
```

Since many Markdown processors (e.g. GitHub) don't support base64 images, to enable images conversion you need to set the `ImagesOutputFolder` and `ImagesBaseUriOverride` properties. The first one specifies where images are actually saved and should be an absolute directory path, the second one is the first part of an offline or online URI which will be combined with the image file name and written in the Markdown file.  
For example, to save images in the same folder of the Markdown document:

```cs
var converter = new DocxToMarkdownConverter()
{
    ImagesOutputFolder = Path.GetDirectoryName(inputFilePath),
    ImagesBaseUriOverride = "", // will produce just the image file name, same effect as "./"
};
converter.Convert(inputFile, outputFile);
```

### DOCX to Markdown string

To produce a Markdown string rather than directly saving to a file path or stream:  

```cs
var converter = new DocxToMarkdownConverter();
string markdown = converter.ConvertToString(inputFile);
```

### Math blocks

Mathematical formulas in the DOCX document will be converted to LaTex syntax and embedded in a block like the following:

$` x=\dfrac{-b\pm \sqrt{b^{2}-4ac}}{2a} `$

Please note that not all Markdown processors support math blocks, and that formatting and non-mathematical content are not currently supported when producing the LaTex syntax.

### Treat specific font families as code (DOCX ➡️ Markdown)

If certain font families should be rendered as inline code / preformatted (for example when code blocks use a custom monospaced font), configure `CodeFontFamilies` with the font family names:

```cs
var converter = new DocxToMarkdownConverter();
converter.CodeFontFamilies = new[] { "Fira Code", "Source Code Pro" };
string markdown = converter.ConvertToString(inputFile);
```

## DOCX to HTML

1. Install the [DocSharp.Docx](https://www.nuget.org/packages/DocSharp.Docx) package from NuGet

2. Use the following code:  

```cs
var converter = new DocxToHtmlConverter();
converter.Convert(inputFile, outputFile); // file paths or streams; inputFile may also be a WordprocessingDocument object
```

The DOCX to HTML converter will preserve images as inline base64 by default.  
Alternatively, it can create external files for images in the same way as the DOCX to Markdown converter if the `ImagesOutputFolder` and `ImagesBaseUriOverride` properties are specified.

### Custom heading style names (DOCX ➡️ Markdown / HTML)

By default the converter recognizes the usual Word heading styles (Heading 1..6). To map additional or custom styles as headings, set `StyleNamingResolver` to a custom resolver before converting. Example:

```cs
var converter = new DocxToMarkdownConverter();
converter.StyleNamingResolver = new CustomStyleResolver();
converter.Convert(inputFile, outputFile);
```

Example of custom `StyleNamingResolver` definition: 

```cs
// Example - treat headings without number as Heading1
public class CustomStyleNamingResolver : DefaultStyleNamingResolver
{
    public override bool IsHeader1Style(string styleId)
    {
        return styleId.Trim().Equals("Heading", StringComparison.OrdinalIgnoreCase) || 
               styleId.Trim().Equals("Header", StringComparison.OrdinalIgnoreCase) || 
               base.IsHeader1Style(styleId);
    }
}
```

See the [DefaultStyleNamingResolver class code](https://github.com/manfromarce/DocSharp/blob/main/src/DocSharp.Docx/Helpers/DefaultStyleNamingResolver.cs) for a complete list of functions that can be overriden.

## DOCX to plain text

To extract plain unformatted text from DOCX documents you can refer to the following code:   

```cs
var converter = new DocxToTxtConverter();
converter.Convert(inputFilePath, "output.txt"); // file paths or streams; inputFile may also be a WordprocessingDocument object
```

Text will be extracted from most elements, including paragraphs, hyperlinks, text boxes and tables.  

### Tables

Table layout is maintained when converting to plain text. For example, if the table has 2 rows and 3 columns the following output will be produced: 

```
+---+---+---+  
| 1 | 2 | 3 |  
+---+---+---+  
| 4 | 5 | 6 |  
+---+---+---+
```

Multi-line paragraphs, lists and merged cells are supported, but nested tables are ignored.  

It is recommended to use a monospaced font (such as Cascadia Code, Consolas or Courier) in the text editor used to view the result (e.g. Notepad or VS Code), so that the characters are aligned correctly. 

## Sub-documents

DOCX documents can contain sub-documents (also called secondary documents) created in the Microsoft Word outline view.  
Since these documents are specified as relative paths, to preserve their content you need to set the `OriginalFolderPath` to the directory containing the main document (and the application must have read access to other files in the folder), like this:  

```cs
var converter = new DocxToHtmlConverter() // or DocxToMarkdownConverter, DocxToTxtConverter
{
    OriginalFolderPath = Path.GetDirectoryName(inputFileName)
};
converter.Convert(inputFileName, outputFileName);
```

For HTML, Markdown and TXT, the content of sub-documents will be added directly to the main document.  
RTF on the other hand supports actual sub-documents similarly to DOCX (at least when opened in Microsoft Word or another RTF reader that understands the file table), so the `OutputFolderPath` also needs to be set:  

```cs
var converter = new DocxToRtfConverter()
{
    OriginalFolderPath = Path.GetDirectoryName(inputFilePath), // This will be used to resolve DOCX sub-documents paths

    OutputFolderPath = Path.GetDirectoryName(outputFilePath) // This will be used to save the converted RTF sub-documents 
                                                             // (it doesn't necessarily have to be the same location as the output document, it can be any folder path).
};
converter.Convert(inputFilePath, outputFilePath);
```

## Header, footer, footnotes, endnotes

For HTML, Markdown and TXT output, since these formats are not paginated the converter behaves as follows:  

- only the first section header and last section footer are preserved
- both footnotes and endnotes are written at the end of the document

However, `ExportHeaderFooter` and `ExportFootnotesEndnotes` can be set to false to ignore these elements if desired.

## Open XML SDK extension methods

The SaveTo extension method can be used to save a WordprocessingDocument object to a separate DOCX, RTF, HTML, Markdown or plain text document:

```cs
using (WordprocessingDocument document = WordprocessingDocument.Create("document.docx", WordprocessingDocumentType.Document))
{
     MainDocumentPart mainPart = wordDocument.AddMainDocumentPart();
     mainPart.Document = new Document();
     Body body = mainPart.Document.AppendChild(new Body());
     Paragraph paragraph = body.AppendChild(new Paragraph());
     Run run = paragraph .AppendChild(new Run());
     run.AppendChild(new Text("Add some text here."));
     document.SaveTo("document.rtf", SaveFormat.Rtf);
}
```

Alternatively, you can specify any option supported by underlying converters like this: 

```cs
document.SaveTo("document.rtf", new RtfSaveOptions() { ImageConverter = new ImageSharpConverter() });
```

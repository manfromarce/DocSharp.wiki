## RTF to DOCX

To convert an RTF document to DOCX: 

1. Install the [DocSharp.Docx](https://www.nuget.org/packages/DocSharp.Docx) package (the RTF -> DOCX converter is included in the Docx package)
2. Use the following code: 

```cs
var converter = new RtfToDocxConverter();
converter.Convert("input.rtf", "output.docx");
```

Input can be a file path, stream or TextReader.  
Output can be a file path or TextReader. 

You can also convert an RTF string directly: 

```cs
var converter = new RtfToDocxConverter();
converter.ConvertString(rtfContent, outputDocxStream);
```

You can customize the output Open XML document type: 

```cs
var converter = new RtfToDocxConverter();
converter.Convert("input.rtf", "output.dotx", WordprocessingDocumentType.Template);
```

The same converter can also return a `WordprocessingDocument` or a byte array if needed:

```cs
using var doc = converter.ToWordprocessingDocument("input.rtf");
// or
byte[] docxBytes = converter.ConvertToBytes("input.rtf");
```

### Default encoding and code page

The default settings should work fine for most conformant RTF documents: by default the document is initially read as ANSI, if a code page is detected (usually specified in the RTF header) it is used to decode subsequent escaped chars (\’xx), otherwise the reader sticks to the default ANSI code page for your system.  

However, you can use the `DefaultEncoding` and `DefaultCodePage` properties to control how unknown or legacy text encodings are interpreted when relevant control words are not found (or not yet) in the RTF. 

Examples:

```cs
// Example: you can use the Windows Western code page (1252) independently from your system culture if you expect to process English content. 
// Otherwise if the code page is not specified in the document, the Rtf reader will use the code page of your system.
var converter2 = new RtfToDocxConverter()
{
	DefaultCodePage = 1252
};
converter2.Convert("input.rtf", "output.docx");
```

```cs
// Example: if the RTF header or control words directly contain characters that are not escaped and not part of ANSI (not conformant document) you can use UTF-8 (or other) as default encoding. 
var converter = new RtfToDocxConverter();
converter.Convert("input.rtf", "output.docx", WordprocessingDocumentType.Document, Encoding.UTF8);
```
Some image formats are not supported depending on the output document, e.g. 
- WEBP, AVIF, JXL, PICT in DOCX
- SVG, GIF, TIFF, JPEG2000, ICO, PCX in RTF
- TIFF, WMF, EMF, JPEG2000, PCX, PICT in HTML, or when viewing Markdown in a web browser. 

However, JPEG2000/PCX in DOCX documents and PICT in RTF documents are very rare.  

Some of these images can be automatically converted to PNG if you install and configure an extra NuGet package (DocSharp.ImageSharp or DocSharp.SystemDrawing). Alternatively, you can create a custom implementation of IImageConverter.

Difference between built-in image converters:
- DocSharp.ImageSharp:
  - Depends on [ImageSharp](https://github.com/SixLabors/ImageSharp), [VectSharp](https://github.com/arklumpus/VectSharp), [CoreJ2K](https://github.com/cinderblocks/CoreJ2K)
  - Cross-platform and fully managed (no native dependencies)
  - Supports JPEG, GIF, PNG, TIFF, BMP, WEBP via ImageSharp (possibly ICO and other formats in a future ImageSharp release)
  - Supports SVG via VectSharp
  - Supports JPEG2000 via CoreJ2k
  - Metafiles, AVIF and JXL are not supported
  - Supported on .NET only (no .NET Framework)
- DocSharp.SystemDrawing
  - Depends on System.Drawing.Common, [SVG.NET](https://github.com/svg-net/SVG), [CoreJ2K](https://github.com/cinderblocks/CoreJ2K)
  - Supported on Windows only (.NET Framework or net8.0-windows / net9.0-windows / net10.0-windows)
  - Supports JPEG, GIF, PNG, TIFF, BMP, WMF, EMF, ICO via System.Drawing
  - Supports SVG via VectSharp
  - Supports JPEG2000 via CoreJ2k
  - WEBP, AVIF and JXL are not supported
- DocSharp.MagickNET
  - Depends on [Magick.NET-Q8-AnyCPU](https://github.com/dlemstra/Magick.NET)
  - Supports all relevant formats
  - Cross-platform for Windows/MacOS/Linux and supports both .NET and .NET Framework
  - Bundles many native libraries and may not work on non-desktop platforms (Android/iOS/WASM)
  - Much heavier dependency than System.Drawing.Common/ImageSharp

How to use:
1. Install the DocSharp.ImageSharp or DocSharp.SystemDrawing package
2. Set the `ImageConverter` property on the desired converter: 
 
```
var converter = new DocxToMarkdownConverter()
{
     // ...
     ImageConverter = new ImageSharpConverter() // or new SystemDrawingConverter()
};
```

```
var converter = new DocxToRtfConverter()
{
     // ...
     ImageConverter = new ImageSharpConverter() // or new SystemDrawingConverter()
};
```

```
var converter = new MarkdownConverter()
{
     // ...
     ImageConverter = new ImageSharpConverter() // or new SystemDrawingConverter()
};
```


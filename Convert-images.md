## Overview of graphics libraries

Some image formats are not supported depending on the output document, e.g. 
- WEBP, AVIF, JXL, PICT in DOCX
- SVG, GIF, TIFF, JPEG2000, ICO, PCX in RTF
- TIFF, WMF, EMF, JPEG2000, PCX, PICT in HTML, or when viewing Markdown in a web browser. 

However, JPEG2000/PCX in DOCX documents and PICT in RTF documents are very rare.  

Many of these images can be automatically converted to PNG if you install and configure an extra NuGet package (DocSharp.ImageSharp, DocSharp.SystemDrawing, DocSharp.MagickNET or DocSharp.SkiaSharp), so that they can be preserved in the output format. Alternatively, you can create a custom implementation of `IImageConverter`.  

Each graphics library has its advantages and drawbacks: 
- DocSharp.ImageSharp:
  - Depends on [ImageSharp](https://github.com/SixLabors/ImageSharp), [VectSharp](https://github.com/arklumpus/VectSharp), [CoreJ2K](https://github.com/cinderblocks/CoreJ2K)
  - Cross-platform and fully managed C# code (no native dependencies). Maximum portability, but might be slightly slower than native libraries.
  - Supports JPEG, GIF, PNG, TIFF, BMP, WEBP via ImageSharp (possibly other formats in a future ImageSharp release, ICO is implemented in v4 that is not published yet, AVIF is being worked on)
  - Supports SVG via VectSharp
  - Supports JPEG2000 via CoreJ2k
  - WMF support is achieved via custom code, but it is not as accurate as GDI+
  - EMF, AVIF, JXL are currently not supported
  - Supported on .NET only (no .NET Framework)
  - Recommended when you want to make sure the code runs exactly the same way on all platforms, do not need .NET Framework support and are willing to accept partial support for metafiles.
- DocSharp.SystemDrawing
  - Depends on System.Drawing.Common, [SVG.NET](https://github.com/svg-net/SVG), [CoreJ2K](https://github.com/cinderblocks/CoreJ2K)
  - Supported on Windows only (.NET Framework or net8.0-windows / net9.0-windows / net10.0-windows), as System.Drawing.Common uses GDI+ and is not supported on non-Windows platforms since .NET 6.
  - Supports JPEG, GIF, PNG, TIFF, BMP, WMF, EMF, ICO via System.Drawing
  - Supports SVG via SVG.NET
  - Supports JPEG2000 via CoreJ2k
  - AVIF and JXL are not supported; WEBP should work starting from Windows 10 1809 according to the documentation.
  - Recommended when your application/library only targets Windows and you need accurate metafile (WMF/EMF) support.
- DocSharp.MagickNET
  - Depends on [Magick.NET-Q8-AnyCPU](https://github.com/dlemstra/Magick.NET)
  - Supports all relevant formats
  - Cross-platform for Windows/MacOS/Linux and supports both .NET and .NET Framework
  - Bundles many native libraries and may not work on non-desktop platforms (Android/iOS/WASM). Few image types are only supported on specific platforms, for example WMF/EMF on Windows, while most (including WEBP, AVIF, HEIF, JXL) are cross-platform.
  - Heavy dependency compared to the others
  - Recommended when you need support for all file formats (or for very complex SVGs for which managed libraries might fail), your application/library mainly targets desktop systems and the heavier package size is acceptable
- DocSharp.SkiaSharp
  - Depends on [SkiaSharp](https://github.com/mono/SkiaSharp), [CoreJ2K](https://github.com/cinderblocks/CoreJ2K), [BitMiracle.LibTiff.NET](https://github.com/BitMiracle/libtiff.net)
  - Cross-platform and performant native-backed renderer
  - You need to install additional SkiaSharp.NativeAssets.* packages to make SkiaSharp work on some platforms
  - Supports common raster formats (JPEG, PNG, GIF, BMP, WEBP) and vector rendering via Svg.Skia.
  - Faster compared to ImageSharp, but support for some formats is platform-dependant (may work differently or not at all on some systems)
  - Smaller footprint compared to Magick.NET, but supports less formats
    - TIFF support is achieved via the BitMiracle.LibTiff.NET library
    - JPEG2000 support is achieved via CoreJ2k
    - WMF support is achieved via custom code, but it is not as accurate as GDI+
    - EMF is not supported
  - Recommended when you need a lightweight, fast native renderer on desktop and mobile platforms, and are willing to accept platform differences
- Of course, the choice will also depend on whether you already have one of these libraries in your project and want to avoid additional dependencies

## How to use

1. Install the [DocSharp.ImageSharp](https://www.nuget.org/packages/DocSharp.ImageSharp), [DocSharp.SystemDrawing](https://www.nuget.org/packages/DocSharp.SystemDrawing), [DocSharp.MagickNET](https://www.nuget.org/packages/DocSharp.MagickNET) or [DocSharp.SkiaSharp](https://www.nuget.org/packages/DocSharp.SkiaSharp) package from NuGet.  
2. Set the `ImageConverter` property on the desired converter, for example:  
 
```cs
var converter = new DocxToMarkdownConverter()
{
     // ...
     ImageConverter = new SystemDrawingConverter()
};
```

```cs
var converter = new DocxToRtfConverter()
{
     // ...
     ImageConverter = new ImageSharpConverter()
};
```

```cs
var converter = new MarkdownConverter()
{
     // ...
     ImageConverter = new MagickConverter()
};
```

```cs
var converter = new DocxToMarkdownConverter()
{
  ImageConverter = new SkiaSharpConverter()
};
```


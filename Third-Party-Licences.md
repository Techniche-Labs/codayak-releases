# Third-party licences

Codayak includes the open-source components below. Each is used under the licence shown; none is licensed under a copyleft or revenue-capped licence. Licences were checked on nuget.org on 24 October 2026.

## PDF reading, writing and page rendering (added in 1.8.0)

| Component | Version | Licence | Used for |
|---|---|---|---|
| PdfPig | 0.1.16 | Apache-2.0 | Reading PDF text and creating and editing PDF files (CreatePdfDocument, EditPdfDocument, text extraction) |
| PDFtoImage | 5.4.0 | MIT | Rendering PDF pages to PNG images so a model can look at them (scanned PDFs and ReadImage) |
| bblanchon.PDFium.Win32 | 152.0.7961 | Apache-2.0 | The PDFium rendering engine (Windows build) used by PDFtoImage |
| SkiaSharp | 4.150.1 | MIT | Image encoding used by PDFtoImage |
| SkiaSharp.NativeAssets.Win32 | 4.150.1 | MIT | The Windows native library of SkiaSharp |
| Tesseract | 5.2.0 | Apache-2.0 | Reading text from pictures and scanned pages on this computer, for models that cannot see pictures; the package carries the Tesseract engine (Apache-2.0) and the Leptonica image library (BSD-2-Clause) as Windows native libraries |
| Tesseract.Data.English | 4.0.0 | Apache-2.0 | The English language data (eng.traineddata, 22.4 MB, the standard Tesseract data set with the neural and legacy engines) that text reading uses |

Only the Windows libraries are shipped with Codayak.

## MCP servers (added in 1.8.0)

Licences for this section were checked on the project's release page and on nuget.org on 12 November 2026.

| Component | Version | Licence | Used for |
|---|---|---|---|
| ModelContextProtocol.Core | 2.4.0 | Apache-2.0 | The official C# SDK of the Model Context Protocol, client side only: connecting to the MCP servers the user adds, listing their tools and calling them |
| Microsoft.Extensions.AI.Abstractions | 10.11.0 | MIT | Content types the SDK depends on |
| Microsoft.Extensions.Logging.Abstractions | 10.0.14 | MIT | Logging interfaces the SDK depends on |
| Microsoft.Extensions.DependencyInjection.Abstractions | 10.0.14 | MIT | Dependency injection interfaces the SDK depends on |
| System.IO.Pipelines | 10.0.14 | MIT | Streams between the SDK and a server |
| System.Net.ServerSentEvents | 10.0.14 | MIT | Reading streamed responses from a web server |
| System.Diagnostics.DiagnosticSource | 10.0.14 | MIT | Diagnostics the SDK depends on |
| System.Text.Json | 10.0.16 | MIT | JSON reading and writing the SDK depends on |

The client packages are pulled in through ModelContextProtocol.Core; its version is pinned in Coda.Tools.csproj.

## Microsoft Visual C++ runtime (added in 1.8.1)

This component is not open source. Microsoft supplies it under its own licence terms.

| Component | Version | Licence | Used for |
|---|---|---|---|
| Microsoft Visual C++ runtime (msvcp140.dll, msvcp140_1.dll, msvcp140_codecvt_ids.dll, vcruntime140.dll, vcruntime140_1.dll) | 14.44.35211 | Microsoft Software License Terms | Running the Windows native libraries that Codayak includes |

## Not used

The following were considered for PDF work and rejected because of their licence terms: PDFsharp and MigraDoc 6.5 (AGPL-3.0-only), QuestPDF (revenue-capped Community licence) and iText (AGPL).

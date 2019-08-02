**Applies to:** Version 2.5.6.0 and below

When trying to process PDF files, you might get an error similar to the screenshot below:

![Encryption error screenshot](https://user-images.githubusercontent.com/2564311/62375222-1798cb00-b53e-11e9-9047-ca845e231aeb.JPG)

The text of the error is as follows:
> Unhandled Exception: PdfSharp.Pdf.IO.PdfReaderException: The PDF document is protected with an encryption not supported by PDFSharp.<br/>
> &emsp; at PdfSharp.Pdf.Security.PdfStandardSecurityHandler.ValidatePassword(String inputPassword)<br/>
> &emsp; at PdfSharp.Pdf.IO.PdfReader.Open(Stream stream, String password, PdfDocumentOpenMode openmode, PdfPasswordProvider passwordProvider)<br/>
> &emsp; at PdfSharp.Pdf.IO.PdfReader.Open(String path, String password, PdfDocumentOpenMode openmode, PdfPasswordProvider provider)<br/>
> &emsp; at SplitPdf.Program.()c__DisplayClass1_0.(ConcatenatePdfs)b__0(String file) in C:\Users\Graham\Documents\Visual Studio 2017\Projects\SplitPdf\SplitPdf\Program.cs:line 75<br/>
> &emsp; at System.Collections.Generic.List`1.ForEach(Action`1 action)<br/>
> &emsp; at SplitPdf.Program.ConcatenatePdfs(List`1 files, String outputFile) in C:\Users\Graham\Documents\Visual Studio 2017\Projects\SplitPdf\SplitPdf\Program.cs:line 83<br/>
> &emsp; at SplitPdf.Program.Main(String[] args) in C:\Users\Graham\Documents\Visual Studio 2017\Projects\SplitPdf\SplitPdf\Program.cs:line 54<br/>

## Workaround

Unfortunately, there are still some encryptions that SplitPdf does not support. This is due to the underlying library used by the software. 

The workaround is to open the document protected by encryption, then PDF Print it to a new document that does not use encryption. You will then be able to process the newly printed document.

### Note about versions

This issue has been confirmed to happen with versions up to and including the one specified above. Always check if there is a later version available, and try to use that.

If you receive this problem on a version later than the one specified, please log a new Github Issue, so the developers can look into it, and either update this article or fix the problem.

_Note: the paths to Program.cs might appear slightly different, depending on what version of SplitPdf you are running when you see the error._

### More information

This article relates to [Issue #7: Exception when processing encrypted PDF files](https://github.com/GrahamDo/SplitPdf/issues/7). Check that issue for more information.
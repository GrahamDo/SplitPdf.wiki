While it's possible to use SplitPDF to simply split PDF files from within the Windows Graphical User Interface, the real power comes from running it on the console.

Here, you can merge multiple PDF files back into one, or perform a manual upgrade check. This is also useful if you want to split PDF files in an automated fashion, perhaps on a schedule.

# Usage
* Split a single PDF file into many:<br/>
`SplitPDF.exe <File>`
* Split multiple PDF files into many (batching):<br/>
`SplitPDF.exe <File1> <File2> <...> <FileN>`
* Merge multiple PDF files into one (creates <OutputFile> at the end):<br/>
`SplitPDF.exe -m <File1> <File2> <...> <FileN> <OutputFile>`
* Perform a manual upgade check:<br/>
`SplitPDF.exe -uc`

For more information about checking for upgrades and keeping SplitPDF up-to-date, click [here](https://github.com/GrahamDo/SplitPdf/wiki/Checking-for-Upgrades-to-SplitPDF).
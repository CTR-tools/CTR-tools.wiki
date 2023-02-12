[[Back to main|Home]]

CTRFramework project source code compilation produces a shared DLL assembly ready to be used by other applications. Within CTR-tools it is used by command line tools, viewer and GUI tool. Given the same version is compiled, all applications can use the same CTRFramework.dll.

## .NET target framework
CTRFramework targets latest LTS .NET Framework version, being 4.8 to date. VRAM section of the code relies on ```System.Drawing``` classes, hence it isn't possible to directly port it to .NET 5+ or .NET Standard at this point.

## Source code
The original framework code is contained in the ```Code``` folder of the CTRFramework project. \
Third party licensed code is located in ```ThirdParty``` folder for static linking. \
NuGet packages are used for dynamic linking, this includes:
* Crc32.NET - https://github.com/force-net/Crc32.NET
* NAudio - https://github.com/naudio/NAudio

## Namespaces
* CTRFramework - base namespace
* [[CTRFramework.Big]] - BIGFILE parser
* [[CTRFramework.Sound]] - sound parsers: HOWL, CSEQ, VAG, XA
* [[CTRFramework.Vram]] - vram and texture parsers: VRM, TIM
* [[CTRFramework.Lang]] - localization file parser: LNG
* [[CTRFramework.Shared]] - various helper classes used in the framework \
--- TO DO, add namespaces for lev and ctr classes, currently in CTRFramework

## Data
All the data used by the framework is located in the ```Data``` folder. Data files are mostly text lists of file names, sample names, versions, etc. Data files are ZIP-compressed and embedded to the compiled DLL.
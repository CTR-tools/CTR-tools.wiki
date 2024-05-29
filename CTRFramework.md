[[Home]] \\ CTRFramework

CTRFramework - is a set of parsers for various file formats found in Crash Team Racing (PS1). CTRFramework project source code compilation produces a shared DLL assembly ready to be used by other applications. Within CTR-tools it is used by command line tools, viewer and GUI tool.

## .NET target framework
CTRFramework currently targets .NET Framework version 4.6.2: it's the oldest framework version officially supported by Microsoft to date. VRAM section of the code relies on ```System.Drawing``` classes, hence it isn't possible to directly port it to .NET 5+ or .NET Standard at this point without a major rewrite.

## Source code
The original framework code is contained in the ```Code``` folder of the CTRFramework project. \
Third party licensed code is located in ```ThirdParty``` folder for static linking. \
NuGet packages are used for dynamic linking, this includes:
* Crc32.NET - https://github.com/force-net/Crc32.NET (CRC32 checksum calculation for hashed audio sample names)
* NAudio - https://github.com/naudio/NAudio (handles CSEQ to MIDI conversion)

## Namespaces
* CTRFramework - base namespace
* [[CTRFramework.Big]] - BIGFILE parser
* [[CTRFramework.Models]] - instanced model parser: CTR
* [[CTRFramework.Audio]] - audio parsers: HOWL, XNF, CSEQ, VAG, XA
* [[CTRFramework.Vram]] - vram and texture parsers: VRM, TIM
* [[CTRFramework.Lang]] - localization file parser: LNG
* [[CTRFramework.Shared]] - various helper classes used in the framework \
--- TO DO, add namespaces for lev classes, currently in the base namespace

## Data
All the additional data used by the framework is located in the ```Data``` folder. Data files are mostly text lists of file names, sample names, versions, etc. Data files are ZIP-compressed and embedded to the compiled DLL. This involves a compiled ```SmallZip``` binary utility ([in the repo](https://github.com/CTR-tools/CTR-tools/blob/master/ctr-tools/CTRFramework/Data/smallzip.exe)), you can replace it with any other zip compression tool of your choice.
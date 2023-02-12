CTRFramework project source code compilation produces a shared DLL assembly ready to be used by other applications. Within CTR-tools it is used by command line tools, viewer and GUI tool. Given the same version is compiled, all applications can use the same CTRFramework.dll.

# Code
All the original framework code is contained in the ```Code``` folder of the CTRFramework project.
Third party licensed code is placed in ```ThirdParty``` folder

## Namespaces
* CTRFramework - base namespace
* [[CTRFramework.Big]] - BIGFILE parser
* [[CTRFramework.Sound]] - sound parsers: HOWL, CSEQ, VAG, XA
* [[CTRFramework.Vram]] - vram and texture parsers: VRM, TIM
* [[CTRFramework.Lang]] - localization file parser: LNG
* [[CTRFramework.Shared]] - various helper classes used in the framework
--- TO DO, add namespaces for lev and ctr classes, currently in CTRFramework

# Data
All the data used by the framework is located in the '''Data''' folder. Data files are mostly text lists of file names, sample names, versions, etc. Data files are ZIP-compressed and embedded to the compiled DLL to reduce size.
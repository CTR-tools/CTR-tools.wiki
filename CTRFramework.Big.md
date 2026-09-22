[[Home]] \\ [[CTRFramework]] \\ Big

This folder contains the code to process BIGFILE.BIG or SAMPLER.BIG found in the root of CTR CD.

## File format
File format is documented in kaitai-struct here:
https://github.com/CTR-tools/CTR-tools/blob/master/formats/ctr_big.ksy

## [BigEntry.cs](../blob/master/ctr-tools/CTRFramework/Code/big/BigEntry.cs)
A class for individual file entry.
* ParseAs method allows to interpret BigEntry data as another class.

## [BigFile.cs](../blob/master/ctr-tools/CTRFramework/Code/big/BigFile.cs)
Main class, provides shared method to create BigFile object from BIG or TXT filelist. Loads all data to RAM.
* BigFile contains a list of BigEntries.

```C#
BigFile big = BigFile.FromFile("somepath\\bigfile.big");

foreach (var e in big)
{
	BigEntry entry = e;
}
```

## [BigFileReader.cs](../blob/master/ctr-tools/CTRFramework/Code/big/BigFileReader.cs)
A reader class for bigfile. Allows to read individual BigEntries from disk without loading it all to RAM.

```C#
using (BigFileReader reader = BigFileReader.FromFile("somepath\\bigfile.big", LoadingMode.ToRam))
{
	while (reader.NextFile())
	{
		BigEntry entry = reader.ReadEntry();
	}
}
```
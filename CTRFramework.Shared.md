This folder contains various generic helper classes, aimed to shrink down the repeating IO code as well as generic types like vectors.

# [BinaryReaderEx.cs](../blob/master/ctr-tools/CTRFramework/Code/shared/BinaryReaderEx.cs)
Extends default BinaryReader with various additional methods to read various types in a single line (i. e., null terminated fixed length string, big endian int32, array of uints, etc.).

# [InstanceList.cs](../blob/master/ctr-tools/CTRFramework/Code/shared/InstanceList.cs)
Contains Instance and InstanceList classes to replicate instance functionality of kaitai-struct.
Used to read a list of objects from the stream (object must implement IRead interface).
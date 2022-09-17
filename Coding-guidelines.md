# Class design
Classes are designed to be read and written in a uniform way. Every IO class is expected to contain:
- an empty ```constructor()``` (fields better be initialized with some default values). 
- a ```constructor(BinaryReaderEx)``` that calls Read method
- a ```Read(BinaryReaderEx)``` method that reads class data starting from current position, ```IRead``` interface
- a ```Write(BinaryReaderEx)``` method that writes class data starting from current position, ```IWrite``` interface.
- a static factory method ```FromReader(BinaryReaderEx)``` that returns a new class instance

If class data can be stored as a standalone file:
- a static factory method ```FromFile(string)``` that wraps reader creation and returns a new class instance
- ```Save(string)``` method that wraps writer creation and saves class data to file

```BinaryReaderEx``` and ```BinaryWriterEx``` are extension classes derived from standard System.IO classes.

# Arrow functions
Arrow function ```=>``` is a preferred way to format oneliners or readonly fields (for example, a static method that just returns a new object)

# var usage
```var``` keyword is accepted for local declarations and ```foreach``` iterators.

# Return early
Early return are preferred for arguments validation, file system checks, etc.
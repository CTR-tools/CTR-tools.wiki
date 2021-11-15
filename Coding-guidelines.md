# Class design
Classes are designed to be read and written in a uniform way. Every IO class is expected to contain:
- an empty ```constructor()``` (fields should be assigned some default values). 
- a ```constructor(BinaryReaderEx)``` that calls Read method
- a ```Read(BinaryReaderEx)``` method that reads class data starting from current position, ```IRead``` interface
- a ```Write(BinaryReaderEx)``` method that writes class data starting from current position, ```IWrite``` interface.
- a static ```FromReader(BinaryReaderEx)``` method that returns class instance

If class data can be stored as a standalone file:
- a static ```FromFile(string)``` method that wraps reader creation and returns new class instance
- ```Save(string)``` method that wraps writer creation and saves class data to file

```BinaryReaderEx``` and ```BinaryWriterEx``` are extension classes derived from standard System.IO classes.
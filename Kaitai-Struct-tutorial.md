Crash Team Racing formats are documented using Kaitai Struct - a general purpose declarative language to generate binary data parsers for various languages. Available KSY files are stored in [formats folder](../tree/master/formats).

Kaitai Struct documentation available here: [https://doc.kaitai.io/index.html](https://doc.kaitai.io/index.html)

How to use Kaitai-Struct Web IDE (lev file example):
* Open [[https://ide.kaitai.io/]] in your browser.
* For LEV files only!!!
  * Make a copy of LEV file
  * Open it in hex editor and remove 1st 4 bytes.
* Drag and drop both ksy and lev files on the page.
* Open Local storage list (files are not uploaded anywhere, they are in your browser's cache).
* Double click both your ksy and lev files.
* There you go, object tree panel shows you the file stucture and the values are highlighted in hex viewer.

![Kaitai Web IDE example](https://i.imgur.com/Y48nEhp.png)
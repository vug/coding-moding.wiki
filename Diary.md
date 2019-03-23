# 2019-03-23

- [Returning string from C function \- Stack Overflow](https://stackoverflow.com/questions/25798977/returning-string-from-c-function) 
  - if `char s[length]` is used in a function and returned, then it won't work. O_o. Because that is "allocating your string on the stack". Either,
  - 1) Allocate memory for string variable in caller function. Or,
  - 2) Use malloc for allocation in the called function. But don't forget to `free` it in the caller function after done.
- [Format of printing bits in C \- Stack Overflow](https://stackoverflow.com/questions/31694349/format-of-printing-bits-in-c)
- [Division \(mathematics\) \- Wikipedia](https://en.wikipedia.org/wiki/Division_(mathematics)) "The division with remainder or Euclidean division of two natural numbers provides a quotient, which is the number of times the second one is contained in the first one, and a remainder..."
- [Local, Global and Static variables in C \- OverIQ\.com](https://overiq.com/c-programming-101/local-global-and-static-variables-in-c/)
- [numpy\.sort — NumPy v1\.10 Manual](https://docs.scipy.org/doc/numpy-1.10.1/reference/generated/numpy.sort.html) kind : {‘quicksort’, ‘mergesort’, ‘heapsort’}, optional
- [How to pipe input to python line by line from linux program? \- Stack Overflow](https://stackoverflow.com/questions/17658512/how-to-pipe-input-to-python-line-by-line-from-linux-program)
```
import sys
for line in sys.stdin:
    sys.stdout.write(line)
```
- [python \- How to read user input until EOF? \- Stack Overflow](https://stackoverflow.com/questions/21235855/how-to-read-user-input-until-eof)
```
from sys import stdin
for line in stdin:
  print(line)
```

# 2019-03-22

- [scanf \- C\+\+ Reference](http://www.cplusplus.com/reference/cstdio/scanf/) "On success, the function returns the number of items of the argument list successfully filled. This count can match the expected number of items or be less (even zero) due to a matching failure, a reading error, or the reach of the end-of-file. ..."
- [Using boolean values in C \- Stack Overflow](https://stackoverflow.com/questions/1921539/using-boolean-values-in-c)
- [Indian Hill C Style and Coding Standards as amended for U of T Zoology UNIX†](http://www.literateprogramming.com/indhill-annot.pdf)
- [C\+\+ programming with Visual Studio Code](https://code.visualstudio.com/docs/languages/cpp)
- [PEP 515: Underscores in Numeric Literals](https://docs.python.org/3.6/whatsnew/3.6.html#whatsnew36-pep515) `123_456_789 == 123456789`
- [Megabyte \- Wikipedia](https://en.wikipedia.org/wiki/Megabyte)
- [Comparator function of qsort\(\) in C \- GeeksforGeeks](https://www.geeksforgeeks.org/comparator-function-of-qsort-in-c/) `void qsort (void* base, size_t num, size_t size, int (*comparator)(const void*,const void*));` from `stdlib.h`.
- [Array initialization \- cppreference\.com](https://en.cppreference.com/w/c/language/array_initialization) Ex: `int a[] = {5, 7, 3};`
- [Use the MSVC toolset from the command line \- Visual Studio \| Microsoft Docs](https://docs.microsoft.com/en-us/cpp/build/building-on-the-command-line?view=vs-2017) `cl` is the command-line compiler of Microsoft
- [Developer Command Prompt for Visual Studio \| Microsoft Docs](https://docs.microsoft.com/en-us/dotnet/framework/tools/developer-command-prompt-for-vs) Search `developer command prompt` in start bar
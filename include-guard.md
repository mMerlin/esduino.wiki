Include Guard, also Header Guard

* [wikipedia](https://en.wikipedia.org/wiki/Include_guard) ¦ somewhat more technical that it should be for a description
* [header include guards](https://riptutorial.com/c/example/7662/header-include-guards)
  * tutorial that starts with the answer, then describes the problem being solved
* [header guards](https://www.learncpp.com/cpp-tutorial/header-guards/)
  * part of a larger c++ tutorial, this demonstrates the problem first

For the typical usage of an include (.h) files, processing it once will provide all of the needed information for a single build (compile). Additional inclusions can cause problems, due to duplicate names.

```c++
#ifndef UNIQUE_NAME_FILE_H
#define UNIQUE_NAME_FILE_H

// Normal include file content

#endif
```

The initial `#ifndef` line checks if the unique name has already been defined. If it does exist, everything up to the corresponding `#endif` is skipped. The `#define` line creates the unique name, so the wrapped *normal* content will only be processed (included) the first time the compiler reads the file.

A project with a single .ino file and single .h file does not require this. Adding more .h and .cpp files to the project often results in the same .h file(s) being included from multiple places. There is no problem with using an include guard when it not needed. The compiler will still process the content exactly once. It is a good habit to provided the guard, so that it will exist when it is needed.

A couple of conventions that are actively enforced:

* Use Java-style camelCase for classes, functions, and variable names. 
* Add [doxygen compatible](http://www.stack.nl/~dimitri/doxygen/manual/docblocks.html) comments to header-files (\*.h) for all classes, fields, and functions. Use regular comments (i.e. "//") for lower-level implementation specific comments within source files (\*.cpp). 
* All class members are prefixed with "m_" to distinguish them from local variables.
* C++11 features such as range-based for loops and appropriate use of `auto` are encouraged. 
* Use `nullptr` instead of `NULL`.
* Never put "using namespace ..." in header files (it infects other header-files)
* Standard indentation is two spaces (not tabs). Continuation of arguments uses 4 spaces. 

Some common styles that are discouraged:

* Currently we don't enforce smart pointers and have systematically attempted to avoid them. Despite their obvious advantages, using them in a consistent way would require a major refactoring and would complicate the syntax. 
* Namespaces are useful, but not yet warranted in this repository. 
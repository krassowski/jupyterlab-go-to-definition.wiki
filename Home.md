Welcome to the jupyterlab-go-to-definition wiki!

Design for making jumping to modules work for all files:
- create symbolic links in a hidden folder, e.g. `.jupyter-symlinks` and open the file using this link:
  - easy on Linux, what about Windows?
  - read and write possible as long as the user has the rights (which is fine)
  - use of symlinks was also suggested in https://github.com/jupyterlab/jupyterlab/issues/6351
- alternative: create a read-only copy in a dir which is removed `atexit()`

Design for jumping to symbols defined in other files: 
- optional (and require support from language analyzer), active by default.
- the analyzer would connect to the server before doing static analysis and try to get the location of the symbol. this is certainly possible for functions and classes, not sure about other objects. This could actually be conditioned on the symbol type (from static analysis):
  - if it is a simple variable do not bother the kernel
  - this has to be a blacklist to enable discovery of symbols imported via `import *`;
- a timeout is needed so that we do not wait forever - then it's better to fall back to static analysis.

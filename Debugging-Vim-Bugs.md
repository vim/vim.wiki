# Building an ASAN -enabled vim

1. uncomment the following line in vim/src/Makefile:
```
SANITIZER_CFLAGS = -g -O0 -fsanitize=address -fno-omit-frame-pointer
```
2. clean and rebuild vim
```
$ cd vim/src/
$ make clean
$ make -j8
```
3. reproduce the issue while redirecting stderr of vim into a file
```
$ ./vim 2> asan log
(perform steps to reproduce the issue)
```
If a memory error is found (overflow, use of free memory…) the file asan.log should contain useful information.

# Creating a GDB stack trace
(to be documented)
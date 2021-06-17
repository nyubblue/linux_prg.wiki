                          Linux c/c++ library
     1. Static library (.a)                  2. dynamic library (.so)



dll.c           => gcc -c dll.c -o dll.o                    ->> create dll.o

dll_util.c      => gcc -c dll_util.c -o dll_util.o          ->> create dll_util.o

create static library : ar rs <destination (.a)>  <object file lib (.o)> <object file (.o)>
* example:  **ar rs dll_util.a dll_util.o **


create dynamic library: 
* create file object for dynamic lib:
dll.c      => gcc -c -fPIC dll.c -o dll.o

dll_util.c      => gcc -c -fPIC dll_util.c -o dll_util.o

create Dynamic Library: gcc dll.o dll_util.o -shared -o libdll.so
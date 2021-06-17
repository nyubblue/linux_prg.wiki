steps1:
gcc -c app.c -o app.o

step2: 
Place the libdll.so file in default location in usr/lib and run "sudo ldconfig"

step3:
gcc app.o -o exe -ldll
or
gcc app.o -o exe *.dll.so

step4: run ./exe
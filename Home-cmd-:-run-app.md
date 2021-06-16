
1. compile the appliation.c
      gcc -g -c application.c -o application.o

2. compile the dll.c
      gcc -g -c dll.c -o dll.o

3. linking and create final executable
      gcc -g application.o dll.o -o exe

4. ./exe
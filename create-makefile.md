`TARGET:exe`
`exe:main.o mylib.a`
	`gcc main.o -o exe -L . mylib.a -lm`
`mylib.a:common_math/common_math.o constants/constants.o`
	`ar rs mylib.a common_math/common_math.o constants/constants.o`
`common_math.o:common_math/common_math.o`
	`gcc -c -I common_math common_math/common_math.c -o common_math/common_math.o`
`constants.o:constants/constants.o`
	`gcc -c -I constants constants/constants.c -o constants/constants.o`
`main.o:main.c`
	`gcc -c -I common_math -I constants main.c -o main.o`
`clean:`
	`rm constants/constants.o`
	`rm common_math/common_math.o`
	`rm main.o`
	`rm mylib.a`
	`rm exe`
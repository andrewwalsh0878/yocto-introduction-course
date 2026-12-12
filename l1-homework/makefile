# Select an appropriate toolchain using CROSS_COMPILE. Specify where libmessage can be found using LD_LIBRARY_PATH (set it to . to use
# that built by this makefile).
export LD_LIBRARY_PATH=.

hello: main.o libmessage.so
	$(CROSS_COMPILE)gcc -L$(LD_LIBRARY_PATH) -o hello main.o -lc -lmessage

main.o: main.c
	$(CROSS_COMPILE)gcc -c -o main.o main.c

libmessage.so: message.o
	$(CROSS_COMPILE)gcc -shared -o libmessage.so message.o

message.o: message.c
	$(CROSS_COMPILE)gcc -c -fpic -o message.o message.c

clean:
	rm -f *.o *.so hello

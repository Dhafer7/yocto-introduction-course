cc = gcc

hello: libmessage.so
	${CROSS_COMPILE}$(cc) main.c  -L. -lmessage -Wl,-rpath,'$$ORIGIN' -o hello

libmessage.so: 
	${CROSS_COMPILE}$(cc) -fPIC  -shared message.c  -o libmessage.so

clean: 
	rm -f libmessage.so hello

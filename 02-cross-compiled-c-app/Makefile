# Cross compiler configuration
CROSS_COMPILE ?= aarch64-linux-
CC = $(CROSS_COMPILE)gcc

# Compiler flags
CFLAGS = -Wall -Wextra -O2

# Target files
TARGET = hello
LIBRARY = libmessage.so

# Default target
all: $(TARGET) $(LIBRARY)

# Compile message.c into position-independent object
message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c message.c -o message.o

# Create shared library
$(LIBRARY): message.o
	$(CC) -shared -o $(LIBRARY) message.o

# Compile main.c
main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

# Link application against shared library
$(TARGET): main.o $(LIBRARY)
	$(CC) -o $(TARGET) main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'

# Clean generated files
clean:
	rm -f $(TARGET) $(LIBRARY) main.o message.o

.PHONY: all clean

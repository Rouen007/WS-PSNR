CXX ?= g++
CXXFLAGS ?= -O2 -Wall -Wextra
LDFLAGS ?= -lm

DIR_INN = ./WS-PSNR
TARGET = main
OBJECTS = $(DIR_INN)/main.o

all: $(TARGET)

$(TARGET): $(OBJECTS)
	$(CXX) $(CXXFLAGS) $(OBJECTS) -o $(TARGET) $(LDFLAGS)

$(DIR_INN)/main.o: $(DIR_INN)/main.cpp
	$(CXX) $(CXXFLAGS) -c $(DIR_INN)/main.cpp -o $(DIR_INN)/main.o

clean:
	rm -f $(OBJECTS) $(TARGET)

.PHONY: all clean

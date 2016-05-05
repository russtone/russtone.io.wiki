### Example
```make
CC = gcc
LD = $(CC)
CFLAGS = -I./include -g
LDFLAGS = -levent
SOURCE_FILES = $(wildcard *.c)
OBJECT_FILES = $(SOURCE_FILES:%.c=%.o)

all: $(TARGET)

$(TARGET): $(OBJECT_FILES)
	$(LD) $^ -o $@ $(LDFLAGS)

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	@rm -f $(OBJECT_FILES) $(TARGET)
```

### All *.c or *.o files
* `$(wildcard *.c)` - all *.c files in directory
* `$(patsubst %.c,%.o,$(wildcard *.c)` - replace .c to .o
* `$(VARIABLE:%.o=%.c)` - also replace .c to .o
* `%` - matching any number of any characters

### Variable assigment
* `VARIABLE = value` - value expanded when the variable is used
* `VARIABLE := value` - value expanded at declaration time
* `VARIABLE ?= value` - set variable only if it doesn't have a value
* `VARIABLE += value` - append supplied value to the existing value

### Automatic variables
* `$@` - the current target
* `$<` - first dependency
* `$^` - all dependencies
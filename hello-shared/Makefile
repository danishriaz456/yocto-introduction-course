CROSS_COMPILE ?=
CC := $(CROSS_COMPILE)gcc

CFLAGS := -Wall -Wextra -O2 -MMD -MP
PICFLAGS := -fPIC
LDFLAGS := -shared
LDLIBS := -L. -lmessage -Wl,-rpath,'$$ORIGIN'

LIB_SRC := message.c
LIB_OBJ := message.o
LIB_SO  := libmessage.so

APP_SRC := main.c
APP_OBJ := main.o
APP_BIN := hello

OBJS := $(LIB_OBJ) $(APP_OBJ)
DEPS := $(OBJS:.o=.d)

.PHONY: all clean

all: $(APP_BIN) $(LIB_SO)

# Position-independent object for the shared library
$(LIB_OBJ): $(LIB_SRC)
	$(CC) $(CFLAGS) $(PICFLAGS) -c $< -o $@

# Shared library built from the PIC object
$(LIB_SO): $(LIB_OBJ)
	$(CC) $(LDFLAGS) $< -o $@

# Application object (does not include library source)
$(APP_OBJ): $(APP_SRC)
	$(CC) $(CFLAGS) -c $< -o $@

# Link application against libmessage.so by library name (-lmessage)
$(APP_BIN): $(APP_OBJ) $(LIB_SO)
	$(CC) $(APP_OBJ) $(LDLIBS) -o $@

-include $(DEPS)

clean:
	rm -f $(APP_BIN) $(LIB_SO) $(OBJS) $(DEPS)
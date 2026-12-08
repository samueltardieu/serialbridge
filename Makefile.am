bin_PROGRAMS = serialbridge setspeed
serialbridge_SOURCES = serialbridge.c speed.c
setspeed_SOURCES = setspeed.c speed.c
noinst_HEADERS = check.h speed.h
AM_CFLAGS = -std=c99
CFLAGS = -O3 -Wall -Wextra

TESTS = tests/loopback.test
EXTRA_DIST = tests/loopback.test

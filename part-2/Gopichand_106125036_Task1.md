# Part 2. The Fuzzing Harness

## Introduction

The goal of this task was to look at a given AFL++ harness. We had to figure out why it was not working well for fuzzing. Then we had to fix the problems and use the corrected harness to make the fuzzing workflow

The target application was a license file parser written in C. We were given a harness (`afl_harness.c`) and a build configuration (`Makefile`). However AFL++ was not making progress because of issues with the setup.

---

## Understanding the Role of a Fuzzing Harness

A fuzzing harness is like a bridge between the fuzzer and the target code. It automatically gives the target application the mutated inputs that AFL++ generates. We do not need to do this

A good harness allows for:

* Fast execution of test cases

* Consistent processing of inputs

* Better code coverage

* Efficient discovery of vulnerabilities

If the harness is not set up correctly AFL++ may run the program but not get useful information about what parts of the code are being covered. This makes it less effective.

---

## Analysis of the Provided Harness

The given harness did the following things:

1. It read the fuzzed input file.

2. It loaded the file contents into memory.

3. It started the license system.

4. It gave the input buffer to the license validation function.

At first the harness seemed to be working because it compiled successfully and AFL++ could start the target.. When we looked closer we found problems that were stopping it from fuzzing efficiently.

---

## Issues Identified

### Issue 1: Missing AFL++ Instrumentation

The biggest problem was in the Makefile.

The fuzzing target was compiled using:

```make

CC_FUZZ = gcc

```

This builds an executable not one that AFL++ can use to measure code coverage.

Because AFL++ needs to know what parts of the code are being run compiling with a compiler means it cannot track execution paths and find new behavior.

#### Original Configuration

```make

CC_FUZZ = gcc

```

#### Fixed Configuration

```make

CC_FUZZ = afl-clang-

```

After we changed this AFL++ could get the coverage information it needed from the target.

### Issue 2: Cleanup of Global State

The target application keeps track of some information while it is running.

The original harness started the license system. Did not clean up after itself.

To make sure each fuzzing iteration starts fresh we added a call to:

```c

cleanup_license_system();

```

This ensures that the license system is reset before each new input is processed.

---

## Vulnerability Analysis

After looking at the source code of the target parser we found a memory-safety problem.

This problem was in the part of the code that handles override records.

### Stack Buffer Overflow

The vulnerable code uses a fixed-size buffer on the stack:

```c

char override_buffer[64];

```

It then copies input data into this buffer using a length that comes from the file:

```c

memcpy(override_buffer, data, len);

```

But it does not check if the length is too big before copying.

If the length is than 64 bytes data will be written past the end of the buffer. This causes a stack-based buffer overflow.

### Impact

This could lead to:

* The application crashing

* Memory being corrupted

* The service being denied

* Possibly code could be run in real-world situations

---

## Fuzzing Process

We used the fixed harness. Compiled it with AFL++ instrumentation. Then we ran it with a set of inputs.

The process was:

1. We made the set of inputs.

2. We built the AFL++ target.

3. We started AFL++ with the harness.

4. We watched the coverage and the test cases that were generated.

5. We looked at the source code to understand what could cause crashes.

The corrected setup let AFL++ test parts of the code that would have been hard to reach with testing.

---

## Lessons Learned

This task showed us that successful fuzzing depends on the target application and the quality of the harness.

A small mistake, like compiling with a compiler instead of an AFL++ instrumented one can make a big difference in how well fuzzing works.

It also reminded us how important it is to check lengths before doing operations like `memcpy()`.

---

## Conclusion

We looked at. Fixed the given AFL++ harness. The main problem was that it was not using AFL++ instrumentation because it was compiled with a compiler.

After we fixed the build configuration and made the execution more consistent the harness worked well for coverage-guided fuzzing.

Looking at the source code also helped us find a stack buffer overflow vulnerability in the license parser. This shows how a good harness can help find security flaws, in real software.
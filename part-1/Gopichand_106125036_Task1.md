# Part 1. Foundations of Fuzzing

## Introduction

The goal of this task was to learn about fuzzing basics and use a fuzzing tool to find vulnerabilities in a C-based application. The target program was `xarinfo` a command-line tool that reads a custom binary archive format (`.xar`). Prints information about its contents.

For this exercise we used AFL++ as the fuzzing tool. The goal was not to find crashes but also to understand how malformed inputs interact with the parser and expose memory-safety issues.

## Environment

* Operating System: Windows 11

* Linux Environment: WSL2 (Ubuntu)

* Fuzzer: AFL++

* Compiler: afl-clang-fast

* Sanitizers: AddressSanitizer (ASan) and UndefinedBehaviorSanitizer (UBSan)

## Understanding the Target

The provided application reads an archive format that starts with the magic bytes:

```text

XAR!

```

The source code showed that the archive contains:

* A file header

* Metadata records

* Chunk records with payload data

* References between metadata and chunks

Since the parser works directly with data and performs multiple memory operations it is a good target for fuzz testing.

## Seed Selection

Seed quality is important for fuzzing performance. AFL++ relies on a set of inputs and mutates them to explore new execution paths.

A minimal seed file was created using the required bytes:

```text

XAR!

```

This seed was chosen because it passes the parsers initial validation checks and allows AFL++ to reach deeper code paths. Random data would typically be rejected immediately limiting code coverage and reducing fuzzing efficiency.

The seed corpus was placed in the input directory. Used as the starting point for AFL++.

## Fuzzing Methodology

The fuzzing workflow consisted of the following steps:

1. Build the target with sanitizers enabled.

2. Create a seed corpus with looking inputs.

3. Compile the program with AFL++ instrumentation.

4. Launch AFL++ using the seed corpus.

5. Monitor generated inputs, crashes and coverage statistics.

6. Analyze both crash behavior and source code to identify the root causes of vulnerabilities.

AFL++ repeatedly executed the target generating mutated inputs and monitoring the program for behavior like crashes, memory corruption and sanitizer violations.

## Findings

During source-code review and fuzzing analysis, multiple memory-safety issues were identified.

### Finding 1: Metadata Creator Buffer Overflow

The metadata parser copies a user-controlled length into a fixed-size buffer without checking if the length fits within the buffer.

Because the buffer has a capacity an excessively large metadata length can cause memory corruption.

**Impact:** Buffer Overflow

### Finding 2: Chunk Label Buffer Overflow

Chunk labels are extracted from file contents. Copied into a fixed-size character array.

The label length is derived from input data. Is not validated before the copy operation.

A crafted input can force the parser to write beyond the buffer bounds.

**Impact:** Buffer Overflow

### Finding 3: Heap Overflow During Chunk Processing

While parsing data, memory is allocated based on one length value but copied using a larger value under certain conditions.

This mismatch can cause more bytes to be written than were originally allocated.

**Impact:** Heap-Based Buffer Overflow

### Finding 4: Out-of-Bounds Read Through Metadata References

The parser follows references without verifying that the referenced location lies within the file boundaries.

A malformed reference can cause the program to read memory outside the intended file buffer.

**Impact:** Out-of-Bounds Read

## AFL++ Results

AFL++ successfully generated inputs that exercised unexpected parser behavior. The generated corpus showed the effectiveness of coverage-guided fuzzing on file parsers.

The fuzzing process produced interesting inputs and crash-inducing test cases preserved in the output directory for further analysis.

## Lessons Learned

This task provided experience with the fuzzing workflow and highlighted the importance of secure input validation. Even small parsers can contain memory-safety issues that are hard to identify through manual testing alone.

The exercise also showed how AFL++ uses seed inputs, coverage feedback and mutation strategies to discover execution paths that're difficult to reach manually.

## Conclusion

Using AFL++ the provided `xarinfo` application was successfully. Analyzed. Multiple memory-safety vulnerabilities were identified, including buffer overflows, heap corruption opportunities and out-of-bounds memory access conditions.

This task reinforced the value of fuzz testing as a vulnerability discovery technique. Provided hands-on experience, with AFL++ seed selection, crash analysis and parser security assessment.
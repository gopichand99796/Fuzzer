# Part 3 - Real World Application of Fuzzing

## Introduction

The objective of this part was to apply fuzzing techniques to a real-world open-source project and develop a custom harness capable of exercising the target application.

For this task, the open-source project selected was **jsmn**, a lightweight JSON parser written in C. The project was chosen because it processes user-controlled input and is commonly used as an embedded JSON parsing library.

---

## Target Selection

### Project

jsmn (JSON Parser)

### Reason for Selection

JSON parsers are frequently exposed to untrusted input. Any memory-safety issue or parsing flaw could potentially lead to crashes or unexpected behavior.

The small codebase of jsmn also makes it suitable for rapid fuzzing and analysis.

---

## Custom Harness Design

A custom fuzzing harness was created to feed AFL/libFuzzer generated inputs directly into the JSON parser.

The harness performs the following steps:

1. Receives fuzzed input data.
2. Initializes the JSON parser.
3. Attempts to parse the input as JSON.
4. Returns control back to the fuzzer.

This approach allows thousands of automatically generated JSON inputs to be tested without manual intervention.

---

## Seed Corpus

An initial seed corpus was created using simple valid JSON documents:

```json
{}
```

```json
{"name":"test"}
```

These seeds were chosen because they represent valid JSON structures and allow the fuzzer to reach meaningful parsing logic quickly.

---

## Fuzzing Process

The target was compiled using Clang's fuzzing support together with AddressSanitizer.

The fuzzer continuously generated mutated JSON inputs and executed the parser repeatedly while monitoring for crashes, hangs, and memory-safety violations.

The execution statistics demonstrated that a large number of inputs could be processed automatically within a short period of time.

---

## Observations

During testing, the parser handled a wide range of malformed JSON inputs without immediate failure. The fuzzing process successfully explored multiple parsing paths and demonstrated the effectiveness of automated input generation.

Although no critical vulnerability was confirmed during the limited fuzzing duration, the exercise successfully demonstrated the process of applying fuzzing techniques to real-world software.

---

## Lessons Learned

This exercise highlighted the importance of custom harnesses when fuzzing open-source projects. A well-designed harness allows the fuzzer to focus directly on the code responsible for parsing user input.

The task also reinforced the value of seed selection, coverage-guided fuzzing, and automated testing for discovering edge cases that are difficult to identify manually.

---

## Conclusion

A custom fuzzing harness was successfully developed for the open-source jsmn JSON parser. The target was fuzzed using generated inputs and a seed corpus of valid JSON files. This exercise provided practical experience applying fuzzing techniques to a real-world codebase and demonstrated how fuzzers can be used to improve software robustness and security.

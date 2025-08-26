# StringHandler Library

## Overview
**StringHandler** is a C++ library designed to provide a comprehensive set of tools for working with strings.
It helps developers manipulate, analyze, and transform string data efficiently while reinforcing key Object-Oriented Programming (OOP) concepts.  

By using **StringHandler**, you gain a deep understanding of how strings work internally and how to solve a variety of common string problems with modular, reusable,
and high-performance code.

---

## Key Features

**StringHandler** provides a wide range of methods to deal with strings, including:

### Case and Character Operations
- Convert all letters to uppercase or lowercase.
- Uppercase the first letter of each word.
- Invert the case of all letters.
- Count capital letters, small letters, vowels, or specific characters.
- Determine if a character is uppercase, lowercase, or a vowel.

### String Manipulation
- Trim leading, trailing, or all whitespace.
- Reverse entire strings or reverse the words within a string.
- Split strings into vectors of words and join them back with custom delimiters.
- Replace words in a string with optional case sensitivity.
- Remove all punctuation characters.

### Array and Vector Utilities
- Count characters in arrays or vectors of strings.
- Reverse words in arrays or vectors efficiently.
- Replace words within vectors of strings.

---

## How This Library Helps You Practice

1. **String Problem-Solving**
   - Solve complex string manipulation problems efficiently.
   - Think about strings both as sequences of characters and as collections of words.

2. **Object-Oriented Programming Practice**
   - Uses OOP principles such as encapsulation, static methods, and class design.
   - Can be extended, modified, or used as a foundation for advanced OOP projects.

3. **Modularity and Reusability**
   - Modular methods allow combination to solve larger problems.
   - Provides both static and instance methods for flexible usage.

---

## Example Usage

```cpp
#include "StringHandler.h"
#include <iostream>
using namespace std;

int main() {
    StringHandler sh("hello world! welcome to stringHandler library.");

    // Uppercase first letter of each word
    cout << sh.upperizTheFirstLetterInEachWord() << endl;

    // Reverse the entire string
    cout << sh.reverse() << endl;

    // Count vowels in the string
    cout << "Vowels: " << sh.countVowels() << endl;

    // Replace word
    cout << sh.replaceWordInString("world", "universe") << endl;

    // Remove punctuation
    cout << sh.removeAllPunctuations() << endl;

    return 0;
}

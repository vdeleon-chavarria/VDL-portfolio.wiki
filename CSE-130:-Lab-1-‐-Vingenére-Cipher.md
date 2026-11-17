# CSE130-Lab1-VDL
Lab 01: Breaking the Byte-wise Vigenére (XOR) Cipher

## Course Information
**School:** University of California, Merced

**Course:** CSE 130 - Introduction to Cryptography

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2026

**Course Description:** Introduces the basic theory and practice of cryptographic techniques used in computer security by exploring the inner workings, mathematical assumptions and foundations of cryptographic primitives and how to use them correctly. Topics include pseudorandom functions, one-way functions, cryptographic hashing, encryption (symmetric and public-key), message integrity, message authentication codes, digital signatures, key management, security protocols and more. Covers the necessary mathematical background, formal definitions of security and proofs of security based on precise definitions and assumptions. A strong mathematical background in probability and statistics is preferred.

**Date of Assignment:** Feb 20, 2026

**Grade:** 100/100

---
## Overview
This lab focuses on implementing Vigenère cipher cryptanalysis using the C programming language. The objective is to understand classical encryption techniques, statistical cryptanalysis, and methods for recovering encryption keys from ciphertext.

The project analyzes a byte-wise Vigenère cipher using XOR operations, frequency analysis, and the Index of Coincidence (IOC). The program estimates the encryption key length, attempts to recover the key, and decrypts the provided ciphertext. Through this exercise, I gained experience with cryptographic algorithms, byte manipulation, statistical analysis, file handling, and C programming.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `vigenere.c — Main C implementation of ciphertext processing, key-length estimation, key recovery, and decryption.
*   `ciphertext.txt` — Contains hexadecimal-encoded ciphertext used for cryptanalysis.
*   `vigenere.exe` — Compiled executable of the C program.

---
## Architectural Breakdown
1. Ciphertext Processing (`vigenere.c`)
The program reads hexadecimal-encoded ciphertext from an external file and converts it into bytes for analysis.
    *   **Key Challenge:** Correctly interpreting hexadecimal data for byte-level cryptographic operations.
    *   **Design Choice:** Used C file-handling functions and hexadecimal conversion techniques to prepare ciphertext for processing.

2. Key-Length Estimation & Statistical Analysis (vigenere.c)
The program analyzes ciphertext patterns to estimate the length of the encryption key.
    *   **Key Challenge:** Identifying repeating encryption patterns without knowing the original key.
    *   **Design Choice:** Applied the Index of Coincidence and byte-frequency analysis to evaluate potential key lengths.

3. Key Recovery & Cryptanalysis (vigenere.c)
The program attempts to reconstruct the encryption key by evaluating possible key bytes.
    *   **Key Challenge:** Identifying likely key values using only encrypted information.
    *   **Design Choice:** Applied XOR operations and heuristic English-text scoring to evaluate candidate keys.

4. Ciphertext Decryption (vigenere.c)
The program uses the estimated key to generate a potential plaintext message.
    *   **Key Challenge:** Applying the recovered key consistently across the ciphertext.
    *   **Design Choice:** Used byte-wise XOR operations and repeating-key indexing to perform decryption.

---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates basic hexadecimal data representation in C without revealing the project's original cryptanalysis or decryption implementation.

```c
#include <stdio.h>

int main() {
    unsigned char sampleByte = 0x4A;

    // Display a byte in hexadecimal format
    printf("Hexadecimal Value: %02X\n", sampleByte);

    return 0;
}
```

---
## Key Technical Takeaways
  *   **Index of Coincidence:** Learned how character-frequency patterns can help estimate encryption key lengths.
  *   **Frequency Analysis:** Applied statistical techniques to evaluate possible key values.
  *   **XOR Operations:** Practiced using bitwise XOR for byte-level encryption and decryption.
---
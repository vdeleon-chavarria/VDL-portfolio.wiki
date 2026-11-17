# CSE130-Lab2-VDL
Lab 02: Block-Cipher Modes of Operation

## Course Information
**School:** University of California, Merced

**Course:** CSE 130 - Introduction to Cryptography

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2026

**Course Description:** Introduces the basic theory and practice of cryptographic techniques used in computer security by exploring the inner workings, mathematical assumptions and foundations of cryptographic primitives and how to use them correctly. Topics include pseudorandom functions, one-way functions, cryptographic hashing, encryption (symmetric and public-key), message integrity, message authentication codes, digital signatures, key management, security protocols and more. Covers the necessary mathematical background, formal definitions of security and proofs of security based on precise definitions and assumptions. A strong mathematical background in probability and statistics is preferred.

**Date of Assignment:** Apr 2, 2026

**Grade:** 90/100

---
## Overview
This lab focuses on implementing and analyzing block cipher modes of operation using Python and the Advanced Encryption Standard (AES). The objective is to understand how different encryption modes process data, protect information, and respond to transmission errors.

The project explores four encryption modes: Electronic Codebook (ECB), Cipher Block Chaining (CBC), Output Feedback (OFB), and Counter Mode (CTR). Using a grayscale image, the program encrypts and decrypts data, introduces controlled ciphertext corruption, and compares encryption performance. Through this exercise, I gained experience with symmetric-key cryptography, byte manipulation, image processing, error propagation, and performance benchmarking.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `BlockCiphers.py` — Main Python implementation of AES encryption modes, image processing, ciphertext corruption, and performance benchmarking.
*   `test_image.bmp` — Original grayscale image used for encryption and decryption experiments.
*   `output/` — Contains encrypted, decrypted, corrupted, and recovered BMP images generated for each encryption mode.
*   `CSE 130 - Lab 2 Report.docx` — Documents the experimental methodology, security analysis, performance results, and observations.

---
## Architectural Breakdown
1. AES Encryption & Block Cipher Modes (`BlockCiphers.py`)
The program implements four AES-based modes of operation to evaluate their differences in data encryption.
    *   **Key Challenge:** Understanding how encryption modes process data blocks and influence ciphertext characteristics.
    *   **Design Choice:** Used Python and PyCryptodome to implement ECB, CBC, OFB, and CTR encryption and decryption.

2. Image Processing & Encryption Visualization (BlockCiphers.py)
The program processes BMP images to visually compare how different encryption modes transform image data.
    *   **Key Challenge:** Preserving image structure while analyzing encrypted pixel information.
    *   **Design Choice:** Used binary file handling and image processing techniques to generate visual comparisons.

3. Ciphertext Corruption & Error Propagation (BlockCiphers.py)
The program introduces controlled modifications to encrypted data and examines their effects after decryption.
    *   **Key Challenge:** Understanding how ciphertext errors affect recovered information across different encryption modes.
    *   **Design Choice:** Applied randomized bit modifications to evaluate error propagation and recovery behavior.

4. Performance Benchmarking & Analysis (BlockCiphers.py, CSE 130 - Lab 2 Report.docx)
The program measures encryption and decryption performance across multiple image sizes.
    *   **Key Challenge:** Comparing computational efficiency as the amount of processed data increases.
    *   **Design Choice:** Used repeated timing measurements and average execution times to evaluate the performance of each mode.

---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates basic byte manipulation in Python without revealing the project's original encryption algorithms or experimental implementation.

```py
# Basic byte representation example
sample_data = b"Hello"

# Display hexadecimal representation
hex_value = sample_data.hex()

print("Hexadecimal Data:", hex_value)
```

---
## Key Technical Takeaways
  *   **Symmetric-Key Cryptography:** Strengthened my understanding of block ciphers and AES encryption.
  *   **Encryption Modes:** Explored the differences between ECB, CBC, OFB, and CTR modes of operation.
  *   **PyCryptodome:** Gained experience using Python cryptographic libraries for block-level encryption.
---
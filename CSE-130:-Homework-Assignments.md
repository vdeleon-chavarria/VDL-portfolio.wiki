# CSE130-HWs-VDL
All CSE 130 Homework assignments

## Course Information
**School:** University of California, Merced

**Course:** CSE 130 - Introduction to Cryptography

**Professor:** Santosh Chandrasekhar

**Term:** Spring 2026

**Course Description:** Introduces the basic theory and practice of cryptographic techniques used in computer security by exploring the inner workings, mathematical assumptions and foundations of cryptographic primitives and how to use them correctly. Topics include pseudorandom functions, one-way functions, cryptographic hashing, encryption (symmetric and public-key), message integrity, message authentication codes, digital signatures, key management, security protocols and more. Covers the necessary mathematical background, formal definitions of security and proofs of security based on precise definitions and assumptions. A strong mathematical background in probability and statistics is preferred.

---
## Overview
This collection contains six homework assignments from CSE 130 – Introduction to Cryptography, focusing on the mathematical foundations, security principles, and theoretical analysis of cryptographic systems.

The assignments explore historical encryption techniques, perfect secrecy, private-key encryption, message authentication, hash functions, and practical symmetric-key cryptographic constructions. Through these exercises, I gained experience with mathematical proofs, probability theory, cryptanalysis, security definitions, and evaluating cryptographic algorithms against potential vulnerabilities.

The coursework emphasizes understanding how cryptographic primitives operate, identifying weaknesses in encryption schemes, and applying formal reasoning to analyze security guarantees.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `HW1_CSE130_VDLC.pdf` — Homework 1: Historical Ciphers.
*   `HW2_CSE130_VDLC.pdf` — Homework 2: Modern Cryptography, Perfect Secrecy, and One-Time Pad.
*   `HW3_CSE130_VDLC.pdf` — Homework 3: Private-Key Encryption.
*   `HW4_CSE130_VDLC.pdf` — Homework 4: Message Authentication Codes and CCA-Secure Encryption.
*   `HW5_CSE130_VDLC.pdf` — Homework 5: Hash Functions and Applications.
*   `HW6_CSE130_VDLC.pdf` — Homework 6: Practical Constructions of Symmetric-Key Primitives.

Each PDF contains written solutions, mathematical reasoning, and theoretical analysis addressing cryptographic concepts introduced throughout the course.

---
## Homework Breakdown
1. Homework 1 - Historical Ciphers
This assignment explores classical encryption methods and statistical approaches to cryptanalysis.
    *   **Key Challenge:** Distinguishing between historical encryption schemes and understanding how language characteristics affect cryptanalysis.
    *   **Topics Covered:** Shift cipher, Vigenère cipher, index of coincidence, letter-frequency analysis, and key-length estimation.

2. Homework 2 – Modern Cryptography, Perfect Secrecy, and One-Time Pad
This assignment examines the mathematical foundations of perfectly secret encryption and the security implications of encryption key usage.
    *   **Key Challenge:** Evaluating whether encryption schemes satisfy perfect secrecy under different message and key distributions.
    *   **Topics Covered:** One-Time Pad (OTP), XOR operations, perfect secrecy, probability distributions, ciphertext analysis, and key reuse vulnerabilities.

3. Homework 3 – Private-Key Encryption
This assignment focuses on computational security and the cryptographic primitives used to construct secure private-key encryption schemes.
    *   **Key Challenge:** Identifying weaknesses in pseudorandom constructions and evaluating encryption security under chosen-plaintext attacks.
    *   **Topics Covered:** Pseudorandom Generators (PRGs), Pseudorandom Functions (PRFs), stream ciphers, CPA security, and distinguishing attacks.

4. Homework 4 – Message Authentication Codes and CCA-Secure Encryption
This assignment examines message authentication, encryption modes, and vulnerabilities related to chosen-ciphertext attacks.
    *   **Key Challenge:** Analyzing encryption modes and identifying weaknesses caused by improper padding or authentication.
    *   **Topics Covered:** CBC-MAC, CBC, OFB, CTR, CCA security, PKCS #7 padding, and padding-oracle attacks.

5. Homework 5 – Hash Functions and Applications
This assignment explores cryptographic hash functions, collision resistance, and their mathematical security properties.
    *   **Key Challenge:** Evaluating modified hash constructions and determining whether they preserve collision resistance.
    *   **Topics Covered:** Merkle-Damgård construction, collision-resistant hashing, birthday paradox, random oracles, and pseudorandom functions.

6. Homework 6 – Practical Constructions of Symmetric-Key Primitives
This assignment focuses on the mathematical structure and security analysis of symmetric-key cryptographic constructions.
    *   **Key Challenge:** Examining vulnerabilities in stream cipher constructions and analyzing the properties of block cipher networks.
    *   **Topics Covered:** Linear Feedback Shift Registers (LFSRs), stream cipher security, key recovery, pseudorandom functions, and Feistel networks.
---
## Problem-Solving & Analysis Approach
Unlike programming-based assignments, this coursework primarily involved mathematical reasoning, security analysis, and written proofs.

The general approach used throughout the assignments included:

1. **Cryptographic Definitions:** Identifying the mathematical assumptions and security properties associated with each construction.
2. **Security Analysis:** Evaluating encryption schemes under defined attack models and identifying potential vulnerabilities.
3. **Mathematical Reasoning:** Applying probability, algebraic properties, and formal proofs to assess cryptographic security.
4. **Cryptanalysis:** Examining how statistical patterns, key reuse, or structural weaknesses may compromise security.
5. **Theoretical Evaluation:** Comparing cryptographic constructions and explaining whether their security guarantees hold.

_Note: This section summarizes the general analytical methods used throughout the coursework without disclosing original homework solutions, proof constructions, or assignment-specific calculations._

---
## Key Technical Takeaways
  *   **Cryptographic Foundations:** Strengthened my understanding of encryption, secrecy, authentication, and computational security.
  *   **Perfect Secrecy:** Learned how message distributions, key generation, and key reuse influence encryption security.
  *   **Pseudorandomness:** Examined PRGs, PRFs, and distinguishing attacks used to evaluate cryptographic constructions.
  *   **Private-Key Encryption:** Studied stream ciphers and the security properties of symmetric-key encryption schemes.
  *   **Security Models:** Applied formal concepts of EAV, CPA, and CCA security when evaluating encryption algorithms.
  *   **Message Authentication:** Explored MAC constructions and their role in protecting message integrity.
  *   **Encryption Modes:** Analyzed CBC, CTR, and OFB modes and their security limitations.
  *   **Hash Functions:** Studied collision resistance, Merkle-Damgård constructions, and random-oracle-based security.
  *   **Symmetric-Key Primitives:** Examined LFSRs and Feistel networks as foundational components of cryptographic systems.
  *   **Mathematical Proofs:** Developed experience constructing security arguments using probability, algebra, and formal reasoning.
---
# networkwalks-password-security-lab
Practical PDF password security assessment using hash extraction and dictionary attacks.
# PDF Password Security Assessment – Networkwalks Week 3

## Project Overview

This project documents a practical cybersecurity exercise completed as part of my Week 3 learning activities with Networkwalks.

The exercise focused on understanding PDF password protection, password hash extraction and dictionary-based password attacks using an authorised practice PDF.

## Objectives

- Understand how password-protected PDF files work.
- Extract a crackable PDF password hash.
- Explore dictionary-based password attacks.
- Understand the importance of strong passwords.
- Verify password recovery against the supplied practice PDF.

## Tools and Technologies

- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- John the Ripper (JTR)
- Kali Linux

## Methodology

### 1. PDF Hash Extraction

Used the Networkwalks Hash Calculator to inspect the supplied encrypted PDF and extract its crackable PDF hash.

### 2. Dictionary Attack

Used the Networkwalks Password Cracker with a larger wordlist to test candidate passwords against the extracted hash.

### 3. Password Recovery

The dictionary attack successfully identified a matching password.

### 4. Verification

Verified the recovered password by opening the supplied practice PDF.

### 5. John the Ripper Practice

Additionally, used John the Ripper in Kali Linux to extract and test the PDF hash through a dictionary attack.

## Results

- Successfully extracted the PDF password hash.
- Performed dictionary-based password attacks.
- Successfully recovered the password of the supplied practice PDF.
- Verified that the PDF could be opened.

## Key Learning Outcomes

- Understanding PDF password hashes.
- Learning how dictionary attacks work.
- Practical experience with John the Ripper.
- Understanding the risks associated with weak passwords.
- Recognising the importance of strong and unique passwords.

## Screenshots

Sanitised screenshots demonstrating the hash extraction, dictionary attack, password recovery and PDF verification are included in the `screenshots` folder.

## Acknowledgements

Thanks to Networkwalks and Waqas Karim for providing the practical learning opportunity and cybersecurity exercises.

## Disclaimer

This project was performed for educational purposes using the practice PDF supplied for the exercise. No third-party files or systems were targeted.

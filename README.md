# 🔐 Secure File Encryption & Decryption System

## 📌 Project Overview
The Secure File Encryption & Decryption System is a Python-based cybersecurity project that protects files using AES-256 encryption and HMAC-SHA256 authentication.

It allows users to encrypt files with a password and securely decrypt them using the same password.

## 🎯 Objective
To implement cryptographic algorithms and understand file encryption, decryption, password-based key derivation, and data integrity.

## ✨ Key Features
- AES-256 File Encryption
- Secure File Decryption
- Password-Based Key Derivation
- Random Salt and IV Generation
- HMAC-SHA256 Authentication
- Data Integrity Verification
- Error Handling

## 🛠️ Technologies Used
- Python
- PyAES
- SHA-256
- HMAC

## 📂 Project Structure
```text
Secure-File-Encryption-Using-AES/
│
├── main.py
├── encryption.py
├── decryption.py
├── requirements.txt
├── README.md
└── sample.txt
```

## ⚙️ Installation

Install the required dependency:

```bash
pip install -r requirements.txt
```

## ▶️ How to Run

Execute the following command:

```bash
python main.py
```

## 🔄 Working Process

1. Run the application.
2. Select the encryption option.
3. Enter the file path and password.
4. The system encrypts the selected file.
5. Select the decryption option.
6. Enter the encrypted file path and the same password.
7. The original file is recovered after successful verification.

## 🔒 Security Features
- AES-256-CBC encryption
- PBKDF2 password-based key derivation
- HMAC-SHA256 authentication
- Random salt and initialization vector

## 🎓 Skills Learned
- Cryptography Fundamentals
- Python Programming
- File Handling
- Encryption and Decryption
- Cybersecurity Concepts

## 👨‍💻 Author
Lakshman.S

## 📌 Project Domain
Cyber Security

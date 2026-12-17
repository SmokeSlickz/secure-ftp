```text
 ____                            _____ _____ ____  
/ ___|  ___  ___ _   _ _ __ ___ |  ___|_   _|  _ \ 
\___ \ / _ \/ __| | | | '__/ _ \| |_    | | | |_) |
 ___) |  __/ (__| |_| | | |  __/|  _|   | | |  __/ 
|____/ \___|\___|\__,_|_|  \___||_|     |_| |_|    
```

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Crypto](https://img.shields.io/badge/crypto-Fernet%20%28cryptography%29-8B5CF6?style=flat)](#how-it-works)
[![Transport](https://img.shields.io/badge/socket-TCP%20localhost%3A65432-009688?style=flat)](#quick-start)
[![Repo](https://img.shields.io/badge/GitHub-SmokeSlickz%2Fsecure--ftp-4457E8?style=flat&logo=github)](https://github.com/SmokeSlickz/secure-ftp/tree/main)

> A lightweight Python file-transfer and encryption repository featuring a Fernet-encrypted TCP client/server workflow (`Encrypted_FTP/`), a decryption script (`decrypt.py`), sample encrypted/decrypted files, and a classical Caesar/Vigenère cipher script (`Encryption_Decryption.py`).

## How it works

The `Encrypted_FTP/` workflow uses symmetric `Fernet` encryption (`cryptography.fernet`) over a raw TCP socket:

- **`Encrypted_FTP/server.py`:** Generates a new Fernet key (`Fernet.generate_key()`), writes it to `secret.key`, listens on `localhost:65432`, accepts one connection, and saves incoming bytes to `received_file.enc`.
- **`Encrypted_FTP/client.py`:** Reads `secret.key`, reads and encrypts the target file (`cipher.encrypt(file_data)`), connects to `localhost:65432`, and transmits the encrypted payload.
- **`Encrypted_FTP/decrypt.py`:** Reads `secret.key`, decrypts `received_file.enc` (`cipher.decrypt(encrypted_data)`), and writes the output to `decrypted_file.txt`.
- **`Encryption_Decryption.py`:** Standalone interactive CLI script implementing Caesar and Vigenère cipher encryption and decryption in a loop until `exit` is entered.

## Quick Start

Install `cryptography` for the `Encrypted_FTP/` scripts:

```bash
git clone [https://github.com/SmokeSlickz/secure-ftp.git](https://github.com/SmokeSlickz/secure-ftp.git)
cd secure-ftp
pip install cryptography
```

### Running the Encrypted Transfer Workflow

1. **Start the server** (generates `secret.key` and listens on `localhost:65432`):

   ```bash
   python Encrypted_FTP/server.py
   ```

2. **Set the file path in `Encrypted_FTP/client.py`:** Update `file_to_send = r'C:\your_path\data.txt'` to point to your file (such as `Encrypted_FTP/data.txt`).
3. **Run the client** to encrypt and send the file:

   ```bash
   python Encrypted_FTP/client.py
   ```

4. **Decrypt the received file** using `decrypt.py` with the matching `secret.key`:

   ```bash
   python Encrypted_FTP/decrypt.py
   ```

*(Note: `server.py` and `client.py` read/write `secret.key` and `received_file.enc` relative to your current working directory, so run them from the same directory or adjust file paths accordingly.)*

## Honest Limitations

- **Hardcoded client path & localhost binding:** `client.py` uses a placeholder Windows path (`r'C:\your_path\data.txt'`), and both `server.py` and `client.py` target `('localhost', 65432)` with a single connection per run (`server_socket.listen(1)`).
- **Symmetric key distribution:** `secret.key` must be shared securely with the sender/decryptor; never commit real secret keys to a repository.
- **No transport TLS or peer authentication:** Data is encrypted with Fernet at the application payload layer rather than wrapped in TLS or authenticated handshakes.
- **Classical ciphers are educational only:** `Encryption_Decryption.py` implements Caesar and Vigenère ciphers for learning and is not suitable for sensitive data.

## Project Layout

```text
secure-ftp/
├── Encrypted_FTP/
│   ├── client.py          # Encrypts file with Fernet and sends over TCP
│   ├── server.py          # Generates secret.key and receives ciphertext over TCP
│   ├── decrypt.py         # Decrypts received_file.enc into decrypted_file.txt
│   └── data.txt           # Sample plaintext file
├── Encryption_Decryption.py  # Standalone Caesar & Vigenère interactive CLI
├── decrypted_file.txt     # Sample decrypted output
├── received_file.enc      # Sample Fernet-encrypted output
├── secret.key             # Sample Fernet key
└── README.md
```

## Repository

Browse the project in [`SmokeSlickz/secure-ftp`](https://github.com/SmokeSlickz/secure-ftp/tree/main).

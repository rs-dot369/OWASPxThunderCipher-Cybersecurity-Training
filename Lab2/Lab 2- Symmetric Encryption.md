## Lab Description

Symmetric encryption uses the same secret key to encrypt and decrypt. In this lab you will see that a strong algorithm is only as secure as the way it is used. Each question hides a different mistake in how a key, a mode or a cipher was used - your job is to find it and exploit it.

What you will learn:

- Understand how XOR-based and block ciphers work
- Analyse ciphertext for patterns that leak information
- Use what you already know about a plaintext to attack a cipher
- Judge how much a key's source affects its real strength
- Write small scripts to automate an attack

Recommended tools: CyberChef, Python 3 with cryptography or pycryptodome

## Step-by-Step Procedure

### Flag #1 — `ciphertext.hex` (From Hex + XOR Brute Force)
- Inspect `ciphertext.hex`:

```
9fa3bea5afaeb988a2bba3aeb9b0b8faa5aca7f894a9b2bff894b3fbb994fab894bcf8ffa0b6
```
- Running **Magic** (even with Intensive mode) in CyberChef does not immediately decode it.
- Initial XOR brute-force attempts on the raw hex string fail because the input must be converted from hexadecimal bytes first.
- Apply **From Hex** in CyberChef first, then run **XOR Brute Force** to recover the key and **Flag #1**.

	<p align="center"> <img src="assets/flag1.png" alt="Base64 decoding in CyberChef" width="700" /> </p>

### Flag #2 — `ciphertexts.txt` (AES-ECB Pattern Detection)

- Review the prompt: find which line (out of 61) in `ciphertexts.txt` was encrypted using **AES in ECB mode**, formatted as `ThunderCipher{3cb_l34ks_p4tt3rns_l1n3_N}`.
- In **ECB mode**, each 16-byte plaintext block is encrypted independently with the same key, so repeated plaintext blocks yield repeated ciphertext blocks.
- Detect the repeated block structure across `ciphertexts.txt` (using a quick script or use gemini for analysis) to locate the repeating pattern on **line 23** (`N = 23`).
	<p align="center"> <img src="assets/flag2-1.png" alt="Base64 decoding in CyberChef" width="700" /> </p>

### Flag #3 — `ciphertext.hex` (Key Recovery with Known Prefix)

1. Decode the hex bytes in `ciphertext.hex` using **From Hex** in CyberChef.
	<p align="center"> <img src="assets/flag3-1.png" alt="Base64 decoding in CyberChef" width="700" /> </p>
2. Apply **XOR** using the known flag format (`ThunderCipher{...}`) and iterative testing until a repeating key pattern emerges in the output.
	<p align="center"> <img src="assets/flag3-2.png" alt="Base64 decoding in CyberChef" width="700" /> </p>
3. Use the recovered key to decrypt the full ciphertext and extract **Flag #3**.
	<p align="center"> <img src="assets/flag3-3.png" alt="Base64 decoding in CyberChef" width="700" /> </p>
### Flag #4 — `vault.bin` (Brute-Forcing a 4-Digit PIN in AES-CBC)

1. Inspect `encrypt.py` to see how the key is derived.
```
import hashlib, os
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

PIN = "????"   # 4-digit PIN - REDACTED
FLAG = b"ThunderCipher{REDACTED}"  

key = hashlib.sha256(PIN.encode()).digest()[:16]   # AES-128 key derived from the PIN

#print(f"[+] Key: {key.hex()}")

iv = os.urandom(16)
padded = FLAG + bytes([16 - len(FLAG) % 16]) * (16 - len(FLAG) % 16)   # PKCS#7
enc = Cipher(algorithms.AES(key), modes.CBC(iv)).encryptor()
open("vault.bin", "wb").write(iv + enc.update(padded) + enc.finalize())
```
2. Because the key is derived from a 4-digit PIN, there are only 10,000 possible combinations (`0000`–`9999`). Brute-force the PIN, strip PKCS#7 padding, and check for `thunder` (case-insensitive).

```
import hashlib
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

data = open("vault.bin", "rb").read()
iv = data[:16]
ct = data[16:]

def strip_pkcs7(buf: bytes) -> bytes:
    if not buf:
        raise ValueError("empty")
    pad = buf[-1]
    if 1 <= pad <= 16 and len(buf) >= pad and buf[-pad:] == bytes([pad]) * pad:
        return buf[:-pad]
    return buf

for pin_num in range(10000):
    pin = f"{pin_num:04d}"
    key = hashlib.sha256(pin.encode()).digest()[:16]
 
    dec = Cipher(algorithms.AES(key), modes.CBC(iv)).decryptor()
    raw = dec.update(ct) + dec.finalize()
    candidate = strip_pkcs7(raw) 
    if b"thunder" in candidate.lower():
        print(f"[+] PIN {pin}: {candidate!r}")
```

4. And we have flag4.
	<p align="center"> <img src="assets/flag4.png" alt="Base64 decoding in CyberChef" width="700" /> </p>

### Flag #5 — `secret.enc` (Using `announcement.txt` and `announcement.enc`)

- Review the provided challenge files: `announcement.txt`, `announcement.enc`, and `secret.enc`.
	<p align="center"> <img src="assets/flag5-1.png" alt="Base64 decoding in CyberChef" width="700" /> </p>
- Correlate the known plaintext/ciphertext pair (`announcement.txt` / `announcement.enc`) to recover the keystream or cipher parameters, then decrypt `secret.enc` to capture **Flag #5**.
	<p align="center"> <img src="assets/flag5-2.png" alt="Base64 decoding in CyberChef" width="700" /> </p>
## Summary Table

|**Flag**|**Target File**|**Vulnerability / Technique**|**Primary Tools**|
|---|---|---|---|
|**Flag #1**|`ciphertext.hex`|Hex decoding + XOR brute force|CyberChef|
|**Flag #2**|`ciphertexts.txt`|AES-ECB block repetition (line 23)|Python / CyberChef|
|**Flag #3**|`ciphertext.hex`|Repeating XOR key recovery (known prefix)|CyberChef|
|**Flag #4**|`vault.bin`|Weak 4-digit PIN KDF + AES-CBC + PKCS#7|Python 3 (`cryptography`)|
|**Flag #5**|`secret.enc`|Key/keystream reuse via `announcement.*`|Python 3 / CyberChef|

Note:- I took help of Generative AI to generate some parts of the script in above scripts.
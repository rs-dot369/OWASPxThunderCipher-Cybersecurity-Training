# Cryptography Lab Writeup

## Lab Description

Cryptography starts here. In this lab, we examine hidden and scrambled messages to determine how each one was protected—or whether it was merely encoded rather than encrypted. Some challenges only require recognizing the right data format, while others require ciphertext analysis, key recovery, and frequency analysis.

### Learning Objectives

- Distinguish between **encoding** and **encryption**    
- Recognize data formats from their character sets and structure
- Identify cipher types by analyzing ciphertext patterns 
- Recover plaintext and keys from historical ciphers
- Leverage known plaintext or guessed words (such as flag prefixes) to speed up cryptanalysis

### Tools Used

- **CyberChef** (`https://gchq.github.io/CyberChef/`)    
- **dcode.fr Cipher Identifier & Solvers** (`https://www.dcode.fr/cipher-identifier`)
- **Text Editor**
- **Python 3**

## Setup

1. Download the Challenge Files archive and extract its contents (`transmission.txt`, `layers.txt`, `message.txt`, `note.txt`, and `report.txt`).    
2. Inspect each file carefully before selecting a decoding or decryption method.

## Flag #1 — `transmission.txt`

### Objective

Decode the intercepted transmission in `transmission.txt` and retrieve the flag.

### Ciphertext

```
=== RELAY TOWER 7 :: INTERCEPT ===

V2VsY29tZSwgcmVjcnVpdC4gWW91ciBmaXJzdCBmbGFnIGlzIFRodW5kZXJDaXBoZXJ7YjRzMzY0XzFzX24wdF8zbmNyeXB0MTBufQ==
```

### Analysis & Solution

1. **Format Identification:** The string uses the standard Base64 character set (`A–Z`, `a–z`, `0–9`, `+`, `/`) and ends with `==` padding, which is a strong indicator of **Base64 encoding**.
2. **Decoding:** Open **CyberChef** and apply the **From Base64** recipe to the intercepted string.
3. **Result:** Decoding reveals the welcome message along with **Flag #1** (`ThunderCipher{****************************}`).
    

> **Screenshot Reference:** 
<p align="center">
  <img src="assets/flag1-base64.png" alt="Base64 decoding in CyberChef" width="700" />
</p>

## Flag #2 — `layers.txt`

### Objective

Remove every layer of encoding wrapping `layers.txt` to uncover the flag.

### Analysis & Solution

1. **Initial Inspection:** Opening `layers.txt` reveals values that initially resemble hexadecimal data, though a direct **From Hex** recipe in CyberChef does not immediately yield readable text.
    
2. **Layer 1 (ASCII Codes):** Running the contents through **dcode.fr's Cipher Identifier** identifies the data as **ASCII Code**. Decoding this layer produces another encoded string.
	<p align="center">
	<img src="assets/flag2-1.png" alt="Base64 decoding in CyberChef" width="700" />
	</p>    
     
3. **Layer 2 (ASCII Codes):** Analyzing the intermediate output again in **dcode.fr** confirms a second **ASCII Code** layer. Decoding it reveals a Base64-encoded string.
    
    <p align="center">
	<img src="assets/flag2-2.png" alt="Base64 decoding in CyberChef" width="700" />
	</p>    
   
    <p align="center">
	<img src="assets/flag2-3.png" alt="Base64 decoding in CyberChef" width="700" />
	</p>    
4. **Layer 3 (Base64):** Decoding the final Base64 string using **CyberChef** (**From Base64**) or **dcode.fr** reveals **Flag #2**.
	 <p align="center">
	<img src="assets/flag2-4.png" alt="Base64 decoding in CyberChef" width="700" />
	</p>    
	<p align="center">
	<img src="assets/flag2-5.png" alt="Base64 decoding in CyberChef" width="700" />
	</p>    
## Flag #3 — `message.txt`

### Objective

Recover the original text of `message.txt` and extract the flag.

### Ciphertext


```
Esp dezcx td nzxtyr qczx esp yzces. Lww deletzyd delj lwpce. Lfespyetnletzy ascldp qzwwzhd: EsfyopcNtaspc{n43d4c_h0fwo_m3_ac0fo}. Cpaple, delj lwpce.
```

### Analysis & Solution

1. **Cipher Identification:** Submitting the ciphertext to **dcode.fr's Cipher Identifier** identifies it as a **ROT / Caesar shift cipher** (notice how `EsfyopcNtaspc{...}` preserves capitalization, punctuation, and digits, matching the structure of `ThunderCipher{...}`).
   
    <p align="center">
	<img src="assets/flag3-1.png" alt="Base64 decoding in CyberChef" width="700" />
	</p>    
1. **Decryption:** Using **CyberChef** (**ROT13** with custom shift value) or **dcode.fr's ROT Cipher** tool shifts the alphabet back to readable English (`The storm is coming from the north. All stations stay alert...`) and reveals **Flag #3**.    
   
    <p align="center">
	<img src="assets/flag3-2.png" alt="Base64 decoding in CyberChef" width="700" />
	</p>    

## Flag #4 — `note.txt`

### Objective

Find the secret key, unlock `note.txt`, and retrieve the flag.

### Analysis & Solution

1. **Cipher Identification:** Reading `note.txt` and analyzing its character distribution in **dcode.fr's Cipher Identifier** indicates a **Vigenère cipher** (a polyalphabetic substitution cipher). 
    <p align="center">
	<img src="assets/flag4-1.png" alt="Base64 decoding in CyberChef" width="700" />
	</p>    
2. **Key Recovery & Decryption:** Using **dcode.fr's Vigenère Cipher** solver (leveraging known plaintext structure like `ThunderCipher{` and frequency analysis), we recover the secret key and decrypt the note to obtain **Flag #4**.  
    <p align="center">
	<img src="assets/flag4-2.png" alt="Base64 decoding in CyberChef" width="700" />
	</p>            

## Flag #5 — `report.txt`

### Objective

Decrypt the intercepted report in `report.txt` and recover the flag.

### Analysis & Solution

1. **Cipher Identification:** Analyzing `report.txt` with **dcode.fr's Cipher Identifier** suggests two primary candidates:
    - **Affine Cipher**    
    - **Monoalphabetic Substitution Cipher**       
    <p align="center">
	<img src="assets/flag2-3.png" alt="Base64 decoding in CyberChef" width="700" />
	</p>    
1. **Testing Candidates:**
    
    - Testing the **Affine Cipher** first does not produce coherent English text.
    - Testing **Monoalphabetic Substitution** successfully reconstructs the readable report via letter frequency analysis and known-word matching.
    <p align="center">
	<img src="assets/flag5-2.png" alt="Base64 decoding in CyberChef" width="700" />
	</p>    
1. **Post-Processing & Cleanup:** The automated substitution solver outputs the flag with uppercase/mismatched casing and a single-character substitution ambiguity:
    
    - Raw recovered output: `THUNDERCIPHER{FR3JU3NCY_4N4LYS1S_W1NS}`
    - Convert the flag contents to lowercase and restore the standard prefix casing: `ThunderCipher{...}`
    - Correct the ambiguous character mapping (`j` $\rightarrow$ `q` in `fr3qu3ncy`)
        
2. **Final Flag:**
    
    ```
    ThunderCipher{****************************}
    ```
    

## Summary

|             |                    |                                                                       |                                               |
| ----------- | ------------------ | --------------------------------------------------------------------- | --------------------------------------------- |
| **Flag**    | **Target File**    | **Protection Mechanism**                                              | **Method / Tools**                            |
| **Flag #1** | `transmission.txt` | Base64 Encoding                                                       | CyberChef (`From Base64`)                     |
| **Flag #2** | `layers.txt`       | Multi-Layer Encoding (ASCII $\rightarrow$ ASCII $\rightarrow$ Base64) | dcode.fr, CyberChef                           |
| **Flag #3** | `message.txt`      | ROT / Caesar Shift Cipher                                             | dcode.fr, CyberChef (`ROT13`)                 |
| **Flag #4** | `note.txt`         | Vigenère Cipher                                                       | dcode.fr Vigenère Solver                      |
| **Flag #5** | `report.txt`       | Monoalphabetic Substitution Cipher                                    | dcode.fr Substitution Solver + Manual Cleanup |
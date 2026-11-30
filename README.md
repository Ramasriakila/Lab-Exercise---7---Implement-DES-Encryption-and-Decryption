# Lab-Exercise---7---Implement-DES-Encryption-and-Decryption

### Aim
To implement the **Data Encryption Standard (DES)** algorithm for encrypting and decrypting a given plaintext using a secret key.

### Procedure
1. Choose a plaintext message and a secret key for DES encryption.
2. Convert the plaintext into a suitable binary/64-bit block format.
3. Apply the **Initial Permutation (IP)** to the 64-bit plaintext block.
4. Divide the block into two 32-bit halves, **Left (L)** and **Right (R)**.
5. Generate the required **16 round keys** from the given 64-bit key.
6. Perform 16 rounds of DES using expansion, XOR, S-box substitution, and permutation.
7. Swap the left and right halves after the 16th round.
8. Apply the **Final Permutation (IP⁻¹)** to obtain the ciphertext.
9. For decryption, use the same DES process with the **16 round keys in reverse order**.
10. Verify that the decrypted ciphertext produces the original plaintext.

### Program
```
from Crypto.Util.Padding import pad, unpad

key = b'12345678' # DES key must be 8 bytes
cipher = DES.new(key, DES.MODE_ECB)

text = b"HelloDES!" # bytes

# PKCS7 padding to 8-byte DES block
padded_text = pad(text, 8)

encrypted = cipher.encrypt(padded_text)

# decrypt
decrypted_padded = cipher.decrypt(encrypted)
decrypted = unpad(decrypted_padded, 8)

print("Original:", text)
print("Encrypted:", encrypted)
print("Decrypted:", decrypted)
```

### Output

<img width="1470" height="820" alt="image" src="https://github.com/user-attachments/assets/80f91d88-3df7-430d-8290-d4d466c26846" />



### Result
Thus, the **DES encryption and decryption algorithm was implemented successfully**, and the original plaintext was correctly recovered after decryption.

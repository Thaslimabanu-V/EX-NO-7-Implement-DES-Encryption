# EX-NO-7-Implement-DES-Encryption

## Aim:

To use the Data Encryption Standard (DES) algorithm for a practical application, such as securing sensitive data transmission in financial transactions.

## ALGORITHM:

1. DES is based on a symmetric key encryption technique that encrypts data in 64-bit blocks.
2. DES uses a Feistel network structure with 16 rounds of processing for encryption.
3. DES has a 64-bit key, but only 56 bits are used for encryption (the remaining 8 bits are for parity).
4. DES applies initial and final permutations along with 16 rounds of substitution and permutation transformations to produce ciphertext.

## Program:
```
#include <openssl/des.h>

int main()
{
    DES_cblock key = "12345678";
    DES_cblock input = "HELLO123";
    DES_cblock output;
    DES_key_schedule ks;

    DES_set_key_unchecked(&key, &ks);
    DES_ecb_encrypt(&input, &output, &ks, DES_ENCRYPT);

    printf("Encrypted Text: ");
    for(int i = 0; i < 8; i++)
        printf("%02X", output[i]);

    return 0;
}
```

## Output:
<img width="430" height="96" alt="Screenshot 2026-12-08 225431" src="https://github.com/user-attachments/assets/e86e61ca-8fb0-4cbd-98ed-f125359d7156" />



## Result:
  The program is executed successfully


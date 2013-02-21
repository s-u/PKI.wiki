Information on using OpenSSL properly and the general use of RSA for encryption, signing etc. is somewhat scarcely documented. This pager attempts to put together some basic information learned from multiple sources. In retrospect it may seem trivial, but it look quite a while to assemble the pieces.

## Basics

Public-key cryptography is essentially based on the ability to encrypt content with one key - the public key - and decrypt it with another key - the private key. The public key can only encrypt, but it cannot decrypt. Thus, it is employed by disseminating the public key which allows others to send encrypted information, but only the holder of the private key (which has to be kept safe) to decrypt it. The most commonly employed algorithm is RSA which relies on the difficulty to factor large integers. The public key consists of an exponent _e_ and modulus _n_ which is a factor of two large primes. The encryption of `x` is simply `x^e mod n`. The private key can only be constructed by knowing the two prime factors of _n_ and essentially boils down to having an exponent _d_ that inverses the encryption so with encrypted `y` we get `y^d mod n = x`.

The above works fine with encryption, but for signing we need the inverse - we want to sign with the private key but only need public key to verify. The nice thing about RSA is that it is symmetric in the sense that if you encrypt with the private key, only the public key can encrypt it - exactly what we need.

Note, however, standards only cover the encryption with public key and decryption with private key, not the other way around. Also signing is only covered with the private key. This is logical, but may be confusing when you are looking for APIs in both directions which don't necessarily exist (i.e. in software the symmetry typically doesn't exist).

## RSA Encryption

Since RSA encryption uses integers, the payload the encrypt has to be of a certain bit length. The length of the key (more precisely modulus) defines the maximum size of the integer that can be encrypted. On the other hand, this means that the payload may have to be padded. To avoid payload attacks, secure encryption uses complicated padding schemes which means the payload is smaller than the key length - this means you have to leave space for the padding. It also means that the size of your message has to vary depending on the key size. Finally, it is expensive, so typically this is used for a small amount of data such as a symmetric key (e.g. AES key) that is used for subsequent transmission.

Anyway, OpenSSL provides two functions: `RSA_public_encrypt` and `RSA_private_decrypt` to encrypt and decrypt given set of bits. The two most useful padding schemes are `RSA_PKCS1_PADDING` (old from PKCS#1 v1.5 standard, 11+ bytes) and `RSA_PKCS1_OAEP_PADDING` (new from PKCS#1 v2.0, 41+ bytes).

The relevant standards: [RFC2313](http://www.ietf.org/rfc/rfc2313.txt) for PKCS#1 v1.5 and [RFC2437](http://www.ietf.org/rfc/rfc2437.txt)

## Key formats

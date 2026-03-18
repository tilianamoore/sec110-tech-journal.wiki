variable: can be applied to data of almost any size but the output will always be the same number of bits.  
pseudo-randomness: creates a semi random but not truly random hash.
password files: hashes of passwords are stored in password files. no one can see the password in plaintext which adds additional security.  
hashes are sometimes combined with salts, its an extra string of numbers and letters added to a password to guarantee a unique hash. this is used to protect against rainbow tables.  
rainbow tables: a table hackers use to search for common password hashes.  
digital signature: hashes are used to verify digital signatures.  
file signatures:  
virus detection: security software can use hashes to detect known or common malware types.  
file sync: hashes are used to check whether there is already a copy of the file on a device and notify the user.  
MD4: 128 bit digests was used in TLS certificates.  
MD5: 128 bit hash, also no longer used as they had the same issue.  
SHA-1:  obsolete  
SHA-2: 256 bit and is commonly used.   
RSA: uses a public key to encrypt the data and a private key to decrypt the data.  
AES: uses the same key to encrypt and decrypt the data. 128/192/256 bits.   
Caesar: each letter is shifted by a fixed number.  
SSL/TLS: used to protect websites and personal data on websites.  
RCS:  
stenography: the practice of hiding information inside another message or object to avoid detection. changing bits in images to hide images.  you can also hide things in the metadata using things like exsiftool.  you can layer encryption and Stenography to better hide information.  

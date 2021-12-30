# Reading an encrypted file
In order to decrypt user file, we will need the private key associated to your contract. This should have been given to you when your contract was first created.

Once you've received user data from the [query endpoint](Querying-Data), you would have received the file content in the form of a `Base64` string.

In order to decrypt the data: 

- It is recommended that the content size is validated. This can be done by  ensuring that the number of bytes >= `352` and is divisible by `16`;
- The encrypted `DSK` is sourced from the first `256` bytes and is asymmetrically decrypted with `decryptRsa2048` using the private key. The output will always be a 32 byte array;
- The Data Initialisation Vector (DIV) is sourced from the next `16` bytes;
the encrypted Hash & Data is sourced from the remaining bytes and is symmetrically decrypted with `decryptAes256` using the `DIV` and `DSK`. The output will always be a variable length byte array, the first `64` bytes of which is the Data Hash, and the remaining bytes is the actual data.
- The data is hashed using `hashSha512`, then the resulting `64` byte Hash is compared to the Data Hash. If they do not match, then the file has been tampered with or corrupted in transit or storage;

## File Anatomy

| Encrypted DSK | DIV | Encrypted Hash & Data |
|-|-|-|
| 256 bytes | 16 bytes| 80+ bytes |

Code snippet in node.js:
```
const decryptData = (key: NodeRSA, response: Buffer): Buffer => {

    // Extract DSK and DIV
    const dsk: Buffer = key.decrypt(response.slice(0, 256)); // initial 256 bytes
    const div: Buffer = response.slice(256, 272); // 16 bytes after DSK
    const encryptedHashAndData: Buffer = response.slice(272); // rest of bytes are encrypted Hash & Data

    // Decrypt concatenated hash and data
    const decipher = crypto.createDecipheriv("aes-256-cbc", dsk, div);
    const hashAndData = Buffer.concat([decipher.update(encryptedHashAndData), decipher.final()]);

    // Separate hash and data
    const hash: Buffer = hashAndData.slice(0, 64); // initial 64 bytes
    const data: Buffer = hashAndData.slice(64); // remaining bytes

    // Validate data
    const dataHash: Buffer = crypto.createHash("sha512").update(data).digest();

    if (!dataHash.equals(hash)) {
        throw new FileDecryptionError("Hash is not valid");
    }

    return data;
};
```
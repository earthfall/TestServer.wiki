# Research on E2E Encryption

ref: [What is end-to-end encryption & how does it work?](https://www.preveil.com/blog/end-to-end-encryption/)
> The security behind end-to-end encryption is enabled by the creation of a [public-private key pair](https://www.preveil.com/blog/public-and-private-key/). This process, also known as asymmetric cryptography, employs separate cryptographic keys for securing and decrypting the message. Public keys are widely disseminated and are used to lock or encrypt a message. Private keys are only known by the owner and are used to unlock or decrypt the message.
>  
> In end-to-end encryption, the system creates public and private cryptographic keys for each person who joins.

# Procedure
1. The end-to-end encrypted system provides each with a public-private key pair, whereby their public keys are stored on the server and their private keys are stored on their device.
2. Alice wants to send Bob an encrypted message. She uses Bob’s public key to encrypt her message to him.
3. When Bob receives the message, he uses his private key on his device to decrypt the message from Alice.
4. When Bob wants to reply, he simply repeats the process, encrypting his message to Alice using Alice’s public key.

# iCloud Case
ref: [iCloud Security Overview](https://support.apple.com/en-us/HT202303)

> For additional privacy and security, many Apple services use end-to-end encryption, which encrypts your information using keys derived from your devices and your device passcode, which only you know. This means that only you can decrypt and access your information, and only on trusted devices where you’re signed in with your Apple ID. 

> End-to-end encryption requires [two-factor authentication for your Apple ID](https://support.apple.com/kb/HT204915) and a passcode set on your devices. Some features using end-to-end encryption may require up-to-date software.

# Envelope Encryption
https://cloud.google.com/kms/docs/envelope-encryption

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
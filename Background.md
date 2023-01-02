# Algorithm
Originally known as Rijndael, it was one of the contestants of NIST’s AES competition featuring multiple algorithms from the open cryptographic community. Rijndael scored highest among the finalists after assessments on both security and
performance. In addition to being able to provide up to TOP SECRET level of
security with high performance on both software and hardware, Rijndael features
multiple key lengths 128, 192, and 256 bits each different number of rounds 10, 12
and 14 respectively.

Initially, the encryption starts by XORing the key and the input data before feeding the result through the rounds. Each round of Rijndael consists of four steps
: SubBytes, ShiftRows, MixColumns and 
Add RoundKey, except for the last round
which requires no column mixing.

![aes_round](https://user-images.githubusercontent.com/62886215/210189736-e4559f55-f72f-41c8-8e9e-bb7e104242ea.PNG)

# Counter Mode Of Operation (CTR)
A block cipher mode of operation is an algorithm that uses a block cipher to provide information security such as confidentiality or authenticity.

In CTR mode, the block cipher generates the next keystream block by encrypting successive values of a "counter". The counter can be any function that produces a sequence that is guaranteed not to repeat for a long time, although an actual increment-by-one counter is the simplest and most popular.

[CTR Mode Block Diagram](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4d/CTR_encryption_2.svg/1920px-CTR_encryption_2.svg.png)

# Why CTR Mode?
Operating block ciphers in CTR Mode has majors advantages:
* [Security](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#ECB-weakness)
* Encryption parallelizable
* Decryption parallelizable
* Random read access
* Hardware Reuse for both enc and dec

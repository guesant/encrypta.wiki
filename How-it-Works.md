## Goals
- Supports all alphabets and symbols
- Bi-directional encryption


## Fundamentals
- [Caesar's Chipher](https://en.wikipedia.org/wiki/Caesar_cipher)
## Algorithm
Here are the keys to encrypt and decrypt your things.
* ### Kutter
  To use Encrypta, you need a Kutter with a random text of 65 characters.

  EncryptaEngine has a function that can generate it, which is called `randKutter`.

* ### Rotation
  **Default: 7**

  Change the order of Kutter

* ### Steps
  **Default: 2**

  Sets the number of encrypted threads.
  For example, if the value is 2, it runs `encrypta(encrypta())`
## Initial Use
It's very easy to use. What you need is your text to be encrypted. So just use the `encrypta` method. 

The first argument being the desired text.



## Goals
- Supports all alphabets and symbols
- Bi-directional encryption


## Algorithm
Encrypta is based on the [Caesar's Chipher](https://en.wikipedia.org/wiki/Caesar_cipher). But it is not safe 😓

* ### What's the difference?
  * ### Random Shift
    Instead of using a plain-alphabet for the displacement (abcde...), Encrypta uses a random alphabet with 65 latin-characters. You can generate another one at any time. This alphabet is called Kutter.  

  * ### Rotation
    You can set the rotation index by changing the order of Kutter. This option does not make much difference 🤷‍♂️

  * ### Extra Security
    Sabemos que a opção anterior não faz direfença
    





## Arguments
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

## Initial Use
* ### Encrypta
  It's very easy to use. What you need is your text to be encrypted. So just use the `encrypta` method. 

  - The first argument being the desired text.

* ### Decrypta
  Just use the `decrypta` method. 
  
  - The first argument is the encrypted text.

## Improved Use
* ### Encrypta/Decrypta
  You can set the Rotation and Steps. 

  - The first argument is the text/encrypted-text.
  - The second argument is rotation.
  - The third argument is steps.

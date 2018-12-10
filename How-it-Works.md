## Goals
- Supports all alphabets and symbols
- Bi-directional encryption


## Algorithm
A Encrypta é baseada na [Caesar's Chipher](https://en.wikipedia.org/wiki/Caesar_cipher). Mas ela não é segura :/

* ### Qual a diferença?
  * ### Deslocamento Aleatório
    Ao invés de utilizar um alfabeto plano para o deslocamento (abcde...), a Encrypta utiliza um alfabeto aleatório com 65 caractéres-latinos que o usuário pode gerar outro quando quiser. Esse alfabeto é chamado de Kutter.
  * ### Rotação
    Você pode definir o índice de rotação, trocando a ordem do Kutter. Você verá que esta opção não faz muita diferença... 
  * ### Segurança Extra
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

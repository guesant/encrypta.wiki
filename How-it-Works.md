Encrypta is an improved version of the Caesar's Cipher.

## Kutter
To use Encrypta, you need a Kutter. It's a key to encrypt and decrypt your things, with a random text of 65 characters.

EncryptaEngine has a function that can generate it, which is called `randKutter`.

## Based on Shift Cipher
The function is the same as the displacement cipher.

Let's look at an example:
```php
TheAlphabet = "abcdefghi..." // Define the alphabet

strpos("a") = 1 // Get the position of "a" on "TheAlphabet"


// Now, move +3 chars...
"a" + 3 = p(1 + 3)
"a" + 3 = p(4)

"a" + 3 = "c"
```

Let's look at the scrambled alphabet:
```php
TheAlphabet = "fgceabdih..." // Define random alphabet

strpos("a") = 5 // Get the position of "a" on "TheAlphabet"

// Now, move +3 chars...
"a" + 3 = p(5 + 3)
"a" + 3 = p(8)

"a" + 3 = "i"
```



## Initial Use
It's very easy to use. What you need is your text to be encrypted. So just use the `encrypta` method. 

The first argument being the desired text.



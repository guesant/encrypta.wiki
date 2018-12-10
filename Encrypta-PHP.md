# Let's use Encrypta with PHP!

## Requirements

You must fit at least this requirements to use Encrypta:

- PHP >= 5.6
- Web server (Apache/Nginx/PHP built-in)

## Installation
First, include Encrypta to your project, with:
```php
require_once("encrypta.php");
```

Now start the Encrypta Engine
```php
$encryptaEngine = new Encrypta();
```

## Kutter
Before use, you need a “Kutter”. Kutter is a key to encrypt and decrypt your things.

### New Kutter
To generate a new Kutter, you can use the method “randKutter”
```php
$encryptaEngine->randKutter();
```
The above example returns something like: `y8xZVGabB2MtwX9jU/QlnA4dsuOfLDYIFS5N+1RqHvKiohcCPWr6JEze=kpT370mg`

### Set Kutter
You must set Kutter for Encrypta to work. You can define as:
```php
$encryptaEngine->setKutter("YOUR_KUTTER_HERE");
```

## Usage
### Encrypta
The use is very simple, only informing the text you get a great result.
```php
$encryptaEngine->encrypta("Não quero falar com Bandeirantes");
```
Output: `LEIEK273Ie0fUSULIXuSUKuK0JregXhuOBsbZ2UFdBw+U4Y7Z=6+lJIJOJkW`

### Decrypta
To decrypt, you can use:
```php
$encryptaEngine->decrypta("LEIEK273Ie0fUSULIXuSUKuK0JregXhuOBsbZ2UFdBw+U4Y7Z=6+lJIJOJkW");
```
Output: `Não quero falar com Bandeirantes`
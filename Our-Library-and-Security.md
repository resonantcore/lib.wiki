## Introduction

The libraries contained within this repository are made available for public consumption. An effort has been made to maintain interoperability.

## Security Problems We Solve and/or Simplify

### SQL Injection

Want to safely select some data from a table without the heavy-handedness of PDO?

```php
$db = new \Resonantcore\Lib\DB($dsn, $username, $password);

$results = $db->q(
    "SELECT * FROM table WHERE col_1 LIKE ? AND col_2 != ?", 
    $_SESSION['username'],
    $_GET['id']
);
```

That's right. We made it a one-liner! There's no excuse to concatenate strings into your SQL queries ever again. (Yes, our example has whitespace, but you could put it all on one line if need be.)

[More information about our DB class is available here](DB).

### Cross-Site Scripting

Sort of. If you just need to escape markup-free HTML, use `\Resonantcore\Lib\Secure::noHTML()`. 

If you need to allow some HTML to render, see [HTMLPurifier](http://htmlpurifier.org/). (We use HTMLPurifier in our framework.)

### Cross-Site Request Forgery

We provide an API that makes it easy to insert and validate a security token. **Requires that `session_start()` was called.** You can optionally HMAC the token with your end-user's IP address and limit the number of unused tokens sitting in session state.

To generate a token:

```php
<form method="post">
    <?php \Resonantcore\Lib\Security\CSRF::insert_token(); ?>
    <!-- ... -->
</form>
```

Validating the token during form processing is as easy as:

```php
if (!empty($_POST) && \Resonantcore\Lib\Security\CSRF::validate_request()) {
    // Your processing code here
}
```

### Authenticated Symmetric Cryptography

Our library, `SAFE` (formerly `SafeAES`), provides two simple interfaces (`encrypt($plaintext, $key)` and `decrypt($ciphertext, $key)`) to facilitate authenticated symmetric encryption. If you need to encrypt data in your app (e.g. for data at rest in a remote database table), using this library is **probably** a lot better than trying to roll your own.

For crypto-nerds who want the cliff notes overview of our implementation:

* We use AES (`MCRYPT_RIJNDAEL_128`) in CBC mode
* We Encrypt-then-MAC (`HMAC-SHA-256`)
* Encryption and authentication keys are derived from the input key via PBKDF2
* Our plaintext padding strategy comes from PKCS#7
* We compare MACs in constant time.
* Our ciphertext outputs are tagged with a version identifier, for future-proofing.

## Security Problems We Don't Solve

This list is subject to shrink with time.

* Cache-timing attacks (patches are being written for PHP 7)
* Replay attacks (valid IV-ciphertext-MAC pairs will pass validation); application logic is the only way to solve these.

### Asymmetric Cryptography

If you want to write asymmetric crypto, you're probably setting yourself up for disaster. Use libsodium instead:

* PHP Extension: [libsodium-php](https://github.com/jedisct1/libsodium-php)
* Native PHP: [Salt](https://github.com/devi/Salt)

### Cross Site Scripting

As I mentioned before, if you need markup, use [HTMLPurifier](http://htmlpurifier.org/).

### File Uploads

Coming soon.

### LDAP/XPath/etc. Injection

While we probably _should_ consider providing simple APIs for this in the future, we don't currently use these technologies.

### Secure Redirects

Though, you could use `urlencode()` and our `SAFE` library to pass destination URLs in an opaque, tamper-resistant way. ;)
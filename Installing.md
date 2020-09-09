## Getting Started

### Software versions
Lesbiaboard is currently targeting PHP 7. The original Acmlmboard XD codebase is compatible with PHP 5.3.7+, with 5.5+ preferred, and this compatibility will likely be retained at least for the time being.

### Required PHP extensions
* mysql / mysqli
* dom / xml
* gd
* openssl (required by PHPMailer)

### Composer
You will also need a copy of Composer: https://getcomposer.org/
You can install Composer and Lesbiaboard's requirements by doing something similar to the following:
```
curl -s https://getcomposer.org/installer | php
php composer.phar install
```
If you do not have shell access on the target webserver, you can run Composer locally and then upload the `vendor/` directory.

## Installing

Once you have all the dependencies and prerequisites, visiting `index.php` in a browser after the server is being hosted for the first time should take you through an automated install process to set up the database.
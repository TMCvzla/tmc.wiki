# Steps to install environment
* Install apache2. (_Latest Version_)
* Install PHP 5.6 (Or Switch between 7 without downgrade).
    1. It can install both 5.6 as 7: See [this](http://www.ingdiaz.org/cambiar-version-php-7-0-php-5-6-ubuntu-16-04/).
* Install MySQL 5.7
* Install PhpMyAdmin. (_Latest Version_)
* Clone de repo. Link [here](https://github.com/TMCvzla/tmc.git)
* On the repo directory, run `composer install` and `composer update` if it is necessary
    1. Some cases need to install missing libs: See [this](https://stackoverflow.com/questions/43408604/php7-install-ext-dom-issue).
    2. If you get a troble like this: `file_put_contents(/home/user/repo/bootstrap/cache/services.php): failed to open stream: No such file or directory`. Create the bootstrap/cache directory and give permisions
* Init App: `php artisan serve`



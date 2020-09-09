The easiest way to install SMW is to use composer following the instructions on the website:

https://www.semantic-mediawiki.org/wiki/Help:Installation

When installing it in the mediawiki docker, there are some annoyances:
* you have to install composer first
* you need to install the php extensions for composer to work
* you have to check SMW compabilities: https://www.semantic-mediawiki.org/wiki/Help:Compatibility

---

Install php extensions

`docker-php-ext-install gd`

Install composer

`php -r "readfile('https://getcomposer.org/installer');" | php`

Install SMW

`php composer.phar require mediawiki/semantic-media-wiki "~3.2" --update-no-dev`
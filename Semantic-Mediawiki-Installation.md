Install php extensions

`docker-php-ext-install gd`

Install composer

`php -r "readfile('https://getcomposer.org/installer');" | php`

Install SMW

`php composer.phar require mediawiki/semantic-media-wiki "~3.2" --update-no-dev`
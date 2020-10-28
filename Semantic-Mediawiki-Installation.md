The easiest way to install SMW is to use composer following the instructions on the website:

https://www.semantic-mediawiki.org/wiki/Help:Installation

When installing it in the mediawiki docker, there are some annoyances:
* you need to install some dependencies, tool and php composer
* you need to install the php extensions for composer to work
* you have to check SMW compabilities: https://www.semantic-mediawiki.org/wiki/Help:Compatibility

---

Install dependencies and tools 

`apt-get install unzip`\
`apt-get install libpng-dev wget vim`

Install php extensions

`docker-php-ext-install gd`

Install composer

`php -r "readfile('https://getcomposer.org/installer');" | php`

Install SMW

`php composer.phar require mediawiki/semantic-media-wiki "~3.2" --update-no-dev`

---

### Problems

* SemanticCite Extension causes internal api error in the Special:Browse page

#### Page Forms

* PageForm (4.9.5) has some problems with SMW (v. 3.2)
* In order to be able to use the Special:CreateClass and Special:CreateProperty pages we have to fix two lines in the corresponding php files (`PageForms/specials/PF_CreateClass.php`  and `PageForms/specials/PF_Create_Property.php`)

```
$possibleTypes = $smwgContLang->getDatatypeLabels();
```

-> 

```
$possibleTypes = smwfContLang()->getDatatypeLabels(); 
```

https://www.mediawiki.org/wiki/Extension_talk:Page_Forms#Internal_Error_for_Special:CreateClass

The `$smwgContLang` global variable has to be replaced with the `smwfContLang()` function call on several occasions.
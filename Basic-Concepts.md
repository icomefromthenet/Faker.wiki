## Locale Objects
These Objects are used by the Text generating Datatypes think of them like a datasource for text generating. Only included locale is English but you may write your own.

### Add Custom Locale
1. Navigate to project directory open extension/faker/locale
2. Create the new file xxxxlocale.php (filenames are lowercase)
3. Fill in the class from quick start below. 
4. Register with factory in bootstrap.php.

Use the following a quick start.
```php
<?php

namespace Faker\Extension\Locale;

use Faker\Text\StringFactoryInterface,
    Faker\Locale\LocaleInterface;

class XXXXLocale implements LocaleInterface
{
    /**
      *  Fetch the consonants from alphabet
      *
      *  @access public
      *  @return \Faker\Test\SimpleTextInterface
      */
    public function getConsonants();
   
    /**
      *  Fetch the vowels from alphabet
      *  
      *  @access public
      *  @return \Faker\Test\SimpleTextInterface
      */
    public function getVowels();
    ;

    /**
      *  Fetch the letters of the alphabet
      *  
      *  @access public
      *  @return \Faker\Test\SimpleTextInterface
      */
    public function getLetters();
    

    /**
      *   Fetch an array of filler text
      *   
      *   @access public
      *   @return array string[]
      */
    public function getFillerText();

    /**
      *  Fetch Hexdecimal alphabet 
      * 
      *  @access public
      *  @return \Faker\Text\SimpleTextInterface
      */
    public function getHex();
    

    /**
      *  Class Constructor
      *
      *  @access public
      *  @param StringFactoryInterface $factory
      *  @return void
      */
    public function __construct(StringFactoryInterface $factory)
    {
        $this->string_factory = $factory;
    }


}
/* End of File */

```

**To register with factory.**
Open the bootstrap file under project/extension/bootstrap.php and scroll down to the section shown below.

```php
<?php
/*
|--------------------------------------------------------------------------
| Faker Locales
|--------------------------------------------------------------------------
|
| Register a new Locale, which provide locale specific text to the generators.
|
| LocaleFactory::registerExtension('xxx','Faker\\Components\\Extension\\Locale\\XXXXLocale');
|
*/ 
```


## Random Generators

Random


## Database connections

## Writers (Formatters)

## Datasources

## DataTypes

## Distributions

## Engines XML,PHP,Entity,Seed

## Generator Composite

## Builder Build events

## Seed Classes

## Writing your own Datatypes

## Writing your own DBAL Column Types
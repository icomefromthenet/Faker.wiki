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

A generator makes pseudo-random numbers PHP includes 2 pseudo-random number generators ```rand()``` and ```mt_rand()```. Faker allows multiple generators to be included inside a schema. A default can be set on schema , table and column each datatype can have their own generator too.

Pseudo-random random number generators are **seeded** with an initial value by running two generators that use the same algorithm with the same seed will will identical values hence pseudo-random. 

If you modify a schema and are careful and keep same seed values your tests are less likely to break.

I found that when the Soushin security extension is installed (many repo installs it comes by default) the generators seeded by the extension and can not be changed. I have included a replacement that implements the Mersenne Twiseter algorithm and recommend its use if Soushin is installed

I have include 3 Generators that can be used

**1. SimpleRandom**
Fast but has bad spread of random values, but will accept a seed.
```xml
<column name="a_column" generatorSeed="100" randomGenerator="simple" />
```
```php
$oRandomGenerator = $oProject->getRandomGeneratorFactory()->create('simple',100);
$oTableBuilder->defaultRandom($oRandomGenerator);
```

**2. SrandRandom**
If you don't care and want to use php random it will accept a seed but if Soushin is installed it won't matter.
```xml
<column name="a_column" generatorSeed="100" randomGenerator="srand" />
```
```php
$oRandomGenerator = $oProject->getRandomGeneratorFactory()->create('srand',100);
$oTableBuilder->defaultRandom($oRandomGenerator);
```

**3. MersenneRandom**
Will accept a seed and good spread of random values and not affected by Soushin Extension

```xml
<column name="a_column" generatorSeed="100" randomGenerator="mersenne" />
```
```php
$oRandomGenerator = $oProject->getRandomGeneratorFactory()->create('mersenne',100);
$oTableBuilder->defaultRandom($oRandomGenerator);
```

## Database connections
Database connections are used to both write and query data from existing databases. 

Adding a new connection can be done by adding a config into the database config file under config/default.php, each connection is an array for example a mysql connection.

```php
array (
    'type' => 'pdo_mysql',
    'schema' => 'myschema',
    'user' => 'root',
    'password' => 'rootpassword',
    'host' => 'localhost',
    'port' => 3306,
    'socket' => false,
    'path' => NULL,
    'memory' => NULL,
    'charset' => false,
    'connectionName' => 'DEVD',
  )
```
 
Each connection requires a unique name in the above the 'connectionName' is DEVD. This database connection can be referened in writers and datasources by that name. 

To create the config file you can run the ```faker:config``` command.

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
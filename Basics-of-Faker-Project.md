## Outline of Project Folders

A Faker Project folder has the following contents:

```
skelton/
├── config
├── dump
├── extension
│   ├── doctrine
│   │   ├── platforms
│   │   └── type
│   ├── faker
│   │   ├── formatter
│   │   └── type
│   └── locale
|   |__ seed
├── sources
└── template
    ├── custom
    ├── phpunit
    └── sql
        ├── db2
        ├── mysql
        ├── oracle
        ├── postgresql
        ├── sqlite
        ├── sqlserver
        ├── sqlserver2005
        └── sqlserver2008
```

**Config Folder**- This where database configs are stored.

**Dump** - This where the generated sql files are placed.

**Template** - Custom Folder for twig templates, for example the SQLFormatter use looks the the platform and under that platform a header and footer template. You add custom templates here.

**Sources** - Where the schema files you write are placed.

**Extension** - This where add new Doctrine ColumnsTypes, Formatters, CustomTypes , Locales and Seed Classes.

## Where does the generated content go?
As the generator executes the content are placed into files under the **dump** folder using the file name settings at the time with each run overwriting the earlier.

## Where place schema files?
Schema files should be added to under the **source** folder. If your using XMLEngine then the schema file need to be and XML file. If your using the FluentInterface or EntityEngine the file with need a PHP extension.

## How to add extensions and seed classes 
Custom PHP Code is added under the **extension** folder.

> All file names must be in lowercase. Though class Names can use CamalCase.

Adding new doctrine ColumnTypes and Plaforms should be placed under the doctrine sub folder, these new
classes must be registered with relevant factories under bootstrap.php.

Adding new Locales should be added to the locale folder and must be registered with relevant factories under bootstrap.php.

Adding CustomTypes and Formatters should be added to the faker sub folder and must be registered with relevant factories under bootstrap.php.

Seed classes must be added to seed sub folder, they are not registered with any factories.

> Classes must use the Faker\Extension namespace.

A new Seed could have

## Running your first project.


## Setup Database Configurations.
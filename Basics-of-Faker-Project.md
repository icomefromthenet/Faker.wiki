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
Schema files should be added to under the **source** folder. If your using XMLEngine then the schema file need to be and XML file. If your using the FluenttInterface or EntityEngine the file with need a PHP extension.

## How to add extensions and seed classes 


## Running your first project.


## Setup Database Configurations.
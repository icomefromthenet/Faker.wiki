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

**Dump** - This folder where the generated sql files are placed.

**Template** - Custom Folder for twig templates, the two provides formatters use the templates under this folder for example sql formatter looks the the platform and under that platform  a header and footer template.

**Sources** - Where the schema files you write are placed.

**Extension** - This where add new doctrine columns, formatters, custom types , locales and Seed Classes.


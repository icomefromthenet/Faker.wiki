This project can be installed via composer or from this repository I recommend the latter this project has many dependencies and I believe there be less trouble using a global install.

### To install using composer.

```json
{
  "require-dev" : {
    "icomefromthenet/faker": "dev-master"
  }
}

```

### To install from git

Clone the repo and run composer to fetch the dependencies required.

```bash
git clone https://github.com/icomefromthenet/Faker.git .
composer.phar install
```

I highly recommend that you install Faker separate from your project.

### Bootstrap a new project.

From inside your project create a new directory to contain fakers project folders.

````bash
mkdir faker
~/lib/faker/bin/faker.php faker:init
```

You are now ready to start a faker project, please continue onto Basics of Faker Project

## Development

### Requirements

- [Composer](https://getcomposer.org/) 1.10+
- [NodeJS](https://nodejs.org/en/) 10.0+
- [Capistrano](https://capistranorb.com/) (optional, for deployment)

### Application Set Up

1. Clone the repository and navigate into that folder.
1. `composer install` to load PHP libraries
1. `npm install` to load JavaScript Libraries
1. `npm run-script build` to build the JavaScript libraries
1. `cp .env.dist .env.local` to set up configuration (edit the with database and AWS libraries)
1. `bin/console doctrine:database:create` to create local database
1. `bin/console doctrine:migrations:migrate` to create database schema
1. `symfony serve` to launch the built-in Symfony Web Server

### Data Import

1. `bin/console app:import-archive-org-data` to update  data from Archive.org for `thepacer` collection.
 - Run with ` --create-volumes` for initial import.
1. `bin/console app:import-contentdm-links` to update links to UT Martin's ContentDM server.

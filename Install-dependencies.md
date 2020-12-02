Zion builder has several composer and Node dependencies that must be installed prior to development.

### PHP Dependencies:
Zion builder uses composer for PHP dependency management. In order to install composer, you can follow the steps [provided by the composer team](https://getcomposer.org/download/)
After you have composer installed, you need to run the following console commands, while being inside the Zion Builder folder:

`composer install`

This command will install all PHP dependencies required by the builder.

### Node Dependencies:
The builder has several node dependencies that help with development. As a package manager, we are using yarn instead of NMP. In order to install these dependencies, you must follow several steps:
* [Install Node JS](https://nodejs.org/en/) 
* [Install Yarn](https://classic.yarnpkg.com/en/docs/install/#debian-stable)
* Install dependencies by running the following command inside the plugin folder `yarn`
Grunt is a JavaScript task runner that the All in One SEO Pack development team uses to automate a few tasks each time new code is committed. This includes, for example, checking if our code is compliant with WordPress Coding Standards.

You first need to install both [node.js](https://nodejs.org/en/download/) and [Composer](https://getcomposer.org/download/).

Official instructions on how to integrate Grunt with PHPStorm can be found here - https://www.jetbrains.com/help/phpstorm/using-grunt-task-runner.html.

We need to install Grunt both globally and locally for each project as a dependency. In order to this, enter the following commands into the CLI (Terminal tab) within PHPStorm:

1. `npm install -g grunt-cli` (global)
2. `npm install grunt --save-dev` (local)

Once Grunt has been integrated, we also need to run the following command in order to add all required dependencies. At the moment of writing, these are:

`npm install grunt-mkdir grunt-phpcs grunt-phpcbf grunt-phplint grunt-contrib-jshint grunt-contrib-uglify grunt-eslint`

## WordPress Code Sniffer

Our dependencies include the [WordPress Code Sniffer](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards ), which also needs to be installed globally. Enter the following command in the directory where you want it to be located:

`composer create-project wp-coding-standards/wpcs --no-dev﻿`

We now need to add the "wpcs/vendor/bin" folder (e.g.: c:\wpcs\vendor\squizlabs\php_codesniffer\bin) as a system variable so we can run `phpcs` commands in the Terminal. If you're not sure how to do this, then refer to [this tutorial](https://docs.telerik.com/teststudio/features/test-runners/add-path-environment-variables).

When we now enter the `phpcs --config-show` into our CLI, we'll see that there's no  known installation path for WordPress Code Sniffer yet. In order to resolve this, run the following command to add a path reference:

`phpcs --config-set installed_paths <path to wpcs directory>﻿` (e.g.: C:/wpcs)

Now we should be able to run Grunt tasks by right-clicking the Gruntfile.js file in PHPStorm.
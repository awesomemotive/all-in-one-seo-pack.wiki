First, install Node.js and Composer.

Now, install Grunt as a global package using the `npm install -g grunt-cli` command in the CLI. Next, run `npm install` to install all remaining Grunt task packages.

One package that can’t be installed via Node.js Package Manager is WordPress Code Sniffer. Run the following command in a folder where phpcs can be installed – `composer create-project wp-coding-standards/wpcs –-no-dev`

In order to use phpcs, we need to set it as a path variable. (Windows: search for “System Variables” / MacOS: edit /etc/paths). Once that’s done, you should be able to enter the following command to let phpcs know which configuration file to use – `phpcs –-config-set installed_paths <path to wpcs dir>`

You can now run individual Grunt tasks by entering `grunt <task>` or run the full task suite by running `grunt default`.
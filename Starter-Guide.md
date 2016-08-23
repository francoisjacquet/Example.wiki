## First things first

Take the time to install the _Example_ module in your RosarioSIS, activate it, browse it, test its functionalities, consult the inline help.

## Install

Installing the _Example_ module, you will notice that it lives in its own folder under `modules/Example/`. **No RosarioSIS core files were directly modified or overwritten**. This concept is key.

## Activate

When activating it, the module is registered in the database. Technically, the [`install.sql`](https://github.com/francoisjacquet/Example/blob/master/install.sql) file was included by RosarioSIS and its SQL queries were executed.

## Browse

Browsing it, you will notice new menu entries. They are all registered in the [`Menu.php`](https://github.com/francoisjacquet/Example/blob/master/Menu.php) file; even when a program is added to an existing / core module: for example, the [_Example Resource_ entry added to the Resource module](https://github.com/francoisjacquet/Example/blob/master/Menu.php#L32).

## ![Inline help](https://www.rosariosis.org/wp-content/uploads/2015/11/icons/Help_icon.png) Help

Reading the inline help, you will understand those texts are the ones present in the [`Help_en.php`](https://github.com/francoisjacquet/Example/blob/master/Help_en.php) file.

## Translate

You can translate your module strings using Poedit. Those translations must be placed in the [`locale/`](https://github.com/francoisjacquet/Example/tree/master/locale) folder. You will find the [French](https://github.com/francoisjacquet/Example/tree/master/locale/fr_FR.utf8/LC_MESSAGES) & [Spanish](https://github.com/francoisjacquet/Example/tree/master/locale/es_ES.utf8/LC_MESSAGES) translations for the Example module along with [some instructions](https://github.com/francoisjacquet/Example/tree/master/locale) here.

The help can be translated too! For example, create a [`Help_es.php`](https://github.com/francoisjacquet/Example/blob/master/Help_es.php) file and place the Spanish here there.

## Action hooks

The action hooks were originally designed for plugins. They let you modify an existing / core program functionality by calling your own function when an action is fired. Those functions are registered in the [`functions.php`](https://github.com/francoisjacquet/Example/blob/master/functions.php) file (optional for modules) which is automatically called by RosarioSIS on **every page**. Consult the [Actions.php file](https://github.com/francoisjacquet/rosariosis/blob/mobile/functions/Actions.php#L10) and find the action tag you need.

## File names

Those above mentioned files, the `install.sql`, `Menu.php`, `Help_en.php`, `locale/`, `functions.php` but also the [`delete.sql`](https://github.com/francoisjacquet/Example/blob/master/delete.sql) and [`README.md`](https://github.com/francoisjacquet/Example/blob/master/README.md) files are **automatically included by RosarioSIS**. For that same reason, they must be **exactly named as this**.

## Action

Now it is time for you to open your code editor, read the source code and comments, learn from it, hack it and experiment!
Please try to respect the following [coding standards](https://github.com/francoisjacquet/rosariosis/blob/mobile/CONTRIBUTING.md#coding-standards).

## Release

Once your code is ready and tested, you can publish your contribution to the world. In order to do this:

- Create a new `git` repository.
- Name it exactly like your module folder (eg.: `My_Module`).
- Place your files inside it; add a [`README.md`](https://github.com/francoisjacquet/Example/blob/master/README.md), [`screenshot.png`](https://github.com/francoisjacquet/Example/blob/master/screenshot.png), an [`icon.png`](https://github.com/francoisjacquet/Example/blob/master/icon.png) and a [`LICENSE`](https://github.com/francoisjacquet/Example/blob/master/LICENSE) file. Then, commit and push.
- Next, try to download your module.
- Install it and activate it.

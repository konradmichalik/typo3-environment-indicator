<div align="center">

![Extension icon](Resources/Public/Icons/Extension.png)

# TYPO3 extension `typo3_environment_indicator`

[![Latest Stable Version](https://typo3-badges.dev/badge/typo3_environment_indicator/version/shields.svg)](https://extensions.typo3.org/extension/typo3_environment_indicator)
![TYPO3](https://img.shields.io/badge/TYPO3-13.4%20%7C%2014.3-orange.svg)
[![Coverage](https://coveralls.io/repos/github/konradmichalik/typo3-environment-indicator/badge.svg?branch=main)](https://coveralls.io/github/konradmichalik/typo3-environment-indicator)
[![CGL](https://img.shields.io/github/actions/workflow/status/konradmichalik/typo3-environment-indicator/cgl.yml?label=cgl&logo=github)](https://github.com/konradmichalik/typo3-environment-indicator/actions/workflows/cgl.yml)
[![Tests](https://img.shields.io/github/actions/workflow/status/konradmichalik/typo3-environment-indicator/tests.yml?label=tests&logo=github)](https://github.com/konradmichalik/typo3-environment-indicator/actions/workflows/tests.yml)
[![License](https://poser.pugx.org/konradmichalik/typo3-environment-indicator/license)](LICENSE.md)

</div>

This extension provides several features to show an environment indicator in the TYPO3 frontend and backend, and beyond (CLI, mails).

> [!NOTE]
> Has it ever happened to you that you changed data on a test system and then realized: oh no, that's the live system. Well, to prevent that from happening (again), I created this extension.

![Environment Indicator Preview](Documentation/Images/intro.jpg)

## ✨ Features

- [**Modified favicon**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/Favicon.html) (frontend + backend): Modifies the original favicon per application context and your configuration.
- [**Page title**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/PageTitle.html) (frontend + backend): Prefixes or suffixes the page title with the application context.
- [**Browser console badge**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/Console.html) (frontend + backend): Prints a styled environment badge to the browser console.
- [**Frontend hint**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/FrontendHint.html) (frontend): Draggable, removable hint with the website title and the application context.
- [**Modified frontend image**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/FrontendImage.html) *(opt-in)* (frontend): Modifies the original frontend image per application context and your configuration.
- [**HTTP response header**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/FrontendHttpHeader.html) *(opt-in)* (frontend): Adds a configurable HTTP response header with the application context.
- [**Robots header**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/FrontendRobots.html) *(opt-in)* (frontend): Sends an `X-Robots-Tag` header to keep non-production environments out of search engines.
- [**Backend toolbar item**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/BackendToolbar.html) (backend): Toolbar item with the application context.
- [**Backend topbar**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/BackendTopbar.html) *(opt-in)* (backend): Colors the backend topbar per application context.
- [**Modified backend logo**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/BackendLogo.html) (backend): Modifies the original backend logo per application context and your configuration.
- [**Dashboard widget**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/DashboardWidget.html) (backend): Dashboard widget showing the environment, preset for `Development*` only.
- [**Backend theme**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/BackendTheme.html) *(experimental, opt-in)* (backend): Colors the whole TYPO3 v14+ backend (primary color, header, sidebar) per environment.
- [**Backend login**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/BackendLogin.html) (backend): Colored environment badge on the backend login screen.
- [**CLI banner**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/CliBanner.html) *(opt-in)* (misc): Prints a colored environment banner to stderr before an interactive console command runs.
- [**Mail subject prefix**](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/MailSubjectPrefix.html) (misc): Prepends the environment to the subject of every mail sent through the TYPO3 Mailer API.

Indicators marked *(opt-in)* are not part of the default configuration presets: either the extension configuration switch for them is off by default (CLI banner, backend theme), or they only ever do something once you [register them yourself](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Configuration/Index.html) (frontend image, HTTP response header, robots header, backend topbar). Everything else works out of the box.

> [!NOTE]
> These environment indicators are mainly for development purposes (e.g. distinguishing between different test systems) and will not show on the live production site by default. They do show in `Production/Staging` and `Production/Standby` application contexts, where they help distinguish those systems from the live site. Indicators you register yourself, such as the [robots header](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/FrontendRobots.html), can still affect live production if you explicitly configure their triggers to do so.

## 🔥 Installation

### Requirements

| Version | TYPO3       | PHP          |
|---------|-------------|--------------|
| 3.x     | 13.4 - 14.x | 8.2 - 8.6    |
| 2.x     | 11.5 - 13.4 | 8.1 - 8.4    |

### Composer

[![Packagist](https://img.shields.io/packagist/v/konradmichalik/typo3-environment-indicator?label=version&logo=packagist)](https://packagist.org/packages/konradmichalik/typo3-environment-indicator)
[![Packagist Downloads](https://img.shields.io/packagist/dt/konradmichalik/typo3-environment-indicator?color=brightgreen)](https://packagist.org/packages/konradmichalik/typo3-environment-indicator)

```bash
composer require konradmichalik/typo3-environment-indicator
```

### TER

[![TER version](https://typo3-badges.dev/badge/typo3_environment_indicator/version/shields.svg)](https://extensions.typo3.org/extension/typo3_environment_indicator)
[![TER downloads](https://typo3-badges.dev/badge/typo3_environment_indicator/downloads/shields.svg)](https://extensions.typo3.org/extension/typo3_environment_indicator)

Download the zip file from [TYPO3 extension repository (TER)](https://extensions.typo3.org/extension/typo3_environment_indicator).

## 🚀 Quick start

The extension works out of the box. After the installation the indicators show up in the preset `Development*`, `Testing*` and `Production/Staging` application contexts. To register your own indicators, disable the default configuration in the extension configuration and add them in your `ext_localconf.php`:

```php
use KonradMichalik\Typo3EnvironmentIndicator\Configuration\Handler;
use KonradMichalik\Typo3EnvironmentIndicator\Configuration\Indicator;
use KonradMichalik\Typo3EnvironmentIndicator\Configuration\Trigger;

Handler::addIndicator(
    triggers: [new Trigger\ApplicationContext('Development*')],
    indicators: [new Indicator\Backend\Toolbar(['color' => '#bd593a'])],
);
```

## 📚 Documentation

Please have a look at the [official extension documentation](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Index.html).

## 🧑‍💻 Contributing

Please have a look at [`CONTRIBUTING.md`](CONTRIBUTING.md).

## 💎 Credits

This project is partly inspired by the [laravel-favicon](https://github.com/beyondcode/laravel-favicon) package.

## ⭐ License

This project is licensed under [GNU General Public License 2.0 (or later)](LICENSE.md).

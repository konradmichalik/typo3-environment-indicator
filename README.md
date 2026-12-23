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

| Icon | Preview | Indicator |
| --- | --- | --- |
| <img src="Documentation/Images/Extension-EI-Favicon.png" width="80" alt="Favicon Icon"> | <img src="Documentation/Images/preview-favicon.png" width="320" alt="Favicon Preview"> | **[Modified favicon](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/Favicon.html)** (frontend + backend)<br><br>Modifies the original favicon per application context and your configuration. |
| <img src="Documentation/Images/Extension-EI-PageTitlePrefix.png" width="80" alt="Page Title Icon"> | <img src="Documentation/Images/preview-page-title-prefix.jpg" width="320" alt="Page Title Preview"> | **[Page title](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/PageTitle.html)** (frontend + backend)<br><br>Prefixes or suffixes the page title with the application context. |
| <img src="Documentation/Images/Extension-EI-BrowserConsole.png" width="80" alt="Console Icon"> | <img src="Documentation/Images/preview-console.png" width="320" alt="Console Preview"> | **[Browser console badge](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/Console.html)** (frontend + backend)<br><br>Prints a styled environment badge to the browser console. |
| <img src="Documentation/Images/Extension-EI-FrontendHint.png" width="80" alt="Frontend Hint Icon"> | <img src="Documentation/Images/preview-frontend-hint.png" width="320" alt="Frontend Hint Preview"> | **[Frontend hint](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/FrontendHint.html)** (frontend)<br><br>Draggable, removable hint with the website title and the application context. |
| <img src="Documentation/Images/Extension-EI-FrontendImage.png" width="80" alt="Frontend Image Icon"> | <img src="Documentation/Images/preview-frontend-image.jpg" width="320" alt="Frontend Image Preview"> | **[Modified frontend image](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/FrontendImage.html)** *(opt-in)* (frontend)<br><br>Modifies the original frontend image per application context and your configuration. |
| <img src="Documentation/Images/Extension-EI-HTTPHeader.png" width="80" alt="Frontend HTTP Header Icon"> | <img src="Documentation/Images/preview-header-environment.png" width="320" alt="Frontend HTTP Header Preview"> | **[HTTP response header](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/FrontendHttpHeader.html)** *(opt-in)* (frontend)<br><br>Adds a configurable HTTP response header with the application context. |
| <img src="Documentation/Images/Extension-EI-XRobots.png" width="80" alt="Frontend Robots Icon"> | <img src="Documentation/Images/preview-header-x-robots.png" width="320" alt="Frontend Robots Preview"> | **[Robots header](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/FrontendRobots.html)** *(opt-in)* (frontend)<br><br>Sends an `X-Robots-Tag` header to keep non-production environments out of search engines. |
| <img src="Documentation/Images/Extension-EI-BackendToolbarItem.png" width="80" alt="Backend Toolbar Item Icon"> | <img src="Documentation/Images/preview-backend-toolbar-item.png" width="320" alt="Backend Toolbar Item Preview"> | **[Backend toolbar item](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/BackendToolbar.html)** (backend)<br><br>Toolbar item with the application context. |
| <img src="Documentation/Images/Extension-EI-BackendTopbar.png" width="80" alt="Backend Topbar Icon"> | <img src="Documentation/Images/preview-backend-topbar.jpg" width="320" alt="Backend Topbar Preview"> | **[Backend topbar](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/BackendTopbar.html)** *(opt-in)* (backend)<br><br>Colors the backend topbar per application context. |
| <img src="Documentation/Images/Extension-EI-BackendLogo.png" width="80" alt="Backend Logo Icon"> | <img src="Documentation/Images/preview-backend-logo.jpg" width="320" alt="Backend Logo Preview"> | **[Modified backend logo](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/BackendLogo.html)** (backend)<br><br>Modifies the original backend logo per application context and your configuration. |
| <img src="Documentation/Images/Extension-EI-DashboardWidget.png" width="80" alt="Dashboard Widget Icon"> | <img src="Documentation/Images/preview-dashboard-widget.jpg" width="320" alt="Dashboard Widget Preview"> | **[Dashboard widget](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/DashboardWidget.html)** (backend)<br><br>Dashboard widget showing the environment, preset for `Development*` only. |
| <img src="Documentation/Images/Extension-EI-BackendTheme.png" width="80" alt="Backend Theme Icon"> | <img src="Documentation/Images/preview-theme.jpg" width="320" alt="Backend Theme Preview"> | **[Backend theme](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/BackendTheme.html)** *(experimental, opt-in)* (backend)<br><br>Colors the whole TYPO3 v14+ backend (primary color, header, sidebar) per environment. |
| <img src="Documentation/Images/Extension-EI-BackendLogin.png" width="80" alt="Backend Login Icon"> | <img src="Documentation/Images/preview-backend-login.jpg" width="320" alt="Backend Login Preview"> | **[Backend login](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/BackendLogin.html)** (backend)<br><br>Colored environment badge on the backend login screen. |
| <img src="Documentation/Images/Extension-EI-CLI.png" width="80" alt="CLI Banner Icon"> | <img src="Documentation/Images/preview-cli-banner.jpg" width="320" alt="CLI Banner Preview"> | **[CLI banner](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/CliBanner.html)** *(opt-in)* (misc)<br><br>Prints a colored environment banner to stderr before an interactive console command runs. |
| <img src="Documentation/Images/Extension-EI-MailSubjectPrefix.png" width="80" alt="Mail Subject Prefix Icon"> | <img src="Documentation/Images/preview-mail-subject-prefix.jpg" width="320" alt="Mail Subject Prefix Preview"> | **[Mail subject prefix](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/MailSubjectPrefix.html)** (misc)<br><br>Prepends the environment to the subject of every mail sent through the TYPO3 Mailer API. |

Indicators marked *(opt-in)* are not part of the default configuration presets: either the extension configuration switch for them is off by default (CLI banner, backend theme), or they only ever do something once you [register them yourself](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Configuration/Index.html) (frontend image, HTTP response header, robots header, backend topbar). Everything else works out of the box.

> [!NOTE]
> These environment indicators are mainly for development purposes (e.g. distinguishing between different test systems) and will not show on the live production site by default. They do show in `Production/Staging` and `Production/Standby` application contexts, where they help distinguish those systems from the live site. Indicators you register yourself, such as the [robots header](https://docs.typo3.org/p/konradmichalik/typo3-environment-indicator/main/en-us/Indicators/FrontendRobots.html), can still affect live production if you explicitly configure their triggers to do so.

## 🔥 Installation

### Requirements

| Version | TYPO3       | PHP          |
|---------|-------------|--------------|
| 4.x     | 13.4, 14.3  | 8.2 - 8.6    |
| 3.x     | 13.4 - 14.x | 8.2 - 8.5    |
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

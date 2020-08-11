# Cakephp Theme Admin

## Installation
You can install this plugin into your CakePHP application using `composer`.

The recommended way to install composer packages is:

`composer require --dev atelfoto/template-admin`

## Enable Plugin

```php
// src/Application.php

public function bootstrap()
{
    $this->addPlugin('Admin');
}
```
or add this

```
bin/cake plugin load Admin
```
## Enable Theme
```php
<?php
// src/Controller/AppController.php

public function beforeRender(Event $event)
{
    $this->viewBuilder()->setTheme('Admin');
}
```
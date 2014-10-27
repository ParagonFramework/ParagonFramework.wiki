Gets an the specific reader for a view by its name in the config file.

### Methodensignatur
```php
/**
 * Returns the view by its name in the config file
 * @param string $role
 * @return ParagonFramework_ConfigReaderView[]
 */
public function getViewByViewName($viewName)
```

### Anwendungsbeispiel
```php
$configReaderView = $configReader->getViewByViewName($userViewName);
```

### Siehe auch
* [ParagonFramework_ConfigReader](ParagonFramework_ConfigReader)
* [ParagonFramework_ConfigReaderView](ParagonFramework_ConfigReaderView)
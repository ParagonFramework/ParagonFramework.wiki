Gets an the specific reader for a view by its name in the config file.

### Methodensignatur
```php
/**
 * 
 * @param string $role
 * @return ParagonFramework_ConfigReaderView[]
 */
public function getViewByViewName($viewName)
```

### Anwendungsbeispiel
```php
        $configReaderViews = $configReader->getViewNamesByUser($user);
```

### Siehe auch
* [ParagonFramework_ConfigReader](ParagonFramework_ConfigReader)
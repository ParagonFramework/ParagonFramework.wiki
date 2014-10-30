Gets an the specific reader for a view by its name in the config file.

### Signature
```php
/**
 * Returns the view by its name in the config file
 * @param string $role
 * @return ParagonFramework_ConfigReaderView[]
 */
public function getViewByViewName($viewName)
```

### Example
```php
$configReaderView = $configReader->getViewByViewName($userViewName);
```

### See also
* [ParagonFramework_ConfigReader](ParagonFramework_ConfigReader)
* [ParagonFramework_ConfigReaderView](ParagonFramework_ConfigReaderView)
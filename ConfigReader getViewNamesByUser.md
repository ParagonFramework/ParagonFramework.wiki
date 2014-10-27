Returns all the views which are associated with this user.

### Methodensignatur
```php
/**
 * Returns the views to the user
 * @param ParagonFramework_Models_User $user
 * @return string[]
 */
public function getViewNamesByUser(ParagonFramework_Models_User $user)
```

### Anwendungsbeispiel
```php
$configReaderViews = $configReader->getViewNamesByUser($user);
```

### Siehe auch
* [ParagonFramework_ConfigReader](ParagonFramework_ConfigReader)
Returns all the views which are associated with this user.

### Signature
```php
/**
 * Returns the views to the user
 * @param ParagonFramework_Models_User $user
 * @return string[]
 */
public function getViewNamesByUser(ParagonFramework_Models_User $user)
```

### Example
```php
$configReaderViews = $configReader->getViewNamesByUser($user);
```

### See also
* [ParagonFramework_ConfigReader](ParagonFramework_ConfigReader)
Returns the current Zend identity (Zend_Auth::getInstance()->getIdentity()).

### Signature
```php
/**
 * Returns the current Zend identity.
 * @return mixed|null
 */
public static function getUser()
```

### Example
```php
$user = ParagonFramework_Models_User::getUser();
```

### See also
* [User](ParagonFramework_Models_User)
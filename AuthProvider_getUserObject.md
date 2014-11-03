This method is used by the [User](ParagonFramework_Models_User) class to gain data from pimcore.

### Signature
```php
private function getUserObject($pimcoreUser)
```

### Example
```php
$username = "user";
$password = "passme";
$user = new ParagonFramework_Models_User($username, $password);
```

### See also
* [ParagonFramework_Helper_AuthProvider](ParagonFramework_Helper_AuthProvider)
* [ParagonFramework_Models_User](ParagonFramework_Models_User)
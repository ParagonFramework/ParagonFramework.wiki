Takes the username and the password, the password is internally saved as hash (uses Pimcore_Tool_Authentication::getPasswordHash($username, $password)).

### Signature
```php
/**
 * @param $username
 * @param $password
 */
public function __construct($username, $password)
```

### Example
```php
$username = "user";
$password = "passme";
$user = new ParagonFramework_Models_User($username, $password);
```

### See also
* [ParagonFramework_Helper_AuthProvider](ParagonFramework_Helper_AuthProvider)
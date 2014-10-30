Returns the current role of the user (saved int the database/cookies).

### Signature
```php
/**
 * returns the preferred Role which is stored in session
 * if there is no stored role than it returns default role
 * @return mixed role
 */
public function getRole()
```

### Example
```php
$user = ParagonFramework_Models_User::getUser();
$role = $user->getRole();
```

### See also
* [User](ParagonFramework_Models_User)
* [User::setRole()](User-setRole)
* [User::getProductsByRole()](User-getProductsByRole)
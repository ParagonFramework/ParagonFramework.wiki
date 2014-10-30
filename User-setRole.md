Changes the current role of the user.

### Remarks
The method ```Zend_Session::destroy()``` must not be called, otherwise the current role will not be saved.

### Methodensignatur
```php
/**
 * sets the role as preferred and stores it in session
 * @param string $role
 */
public function setRole($role)
```

### Anwendungsbeispiel
```php
$user = ParagonFramework_Models_User::getUser();
$user->setRole('glossary');
```

### Siehe auch
* [User](ParagonFramework_Models_User)
* [User::getRole()](User-getRole)
* [User::getProductsByRole()](User-getProductsByRole)
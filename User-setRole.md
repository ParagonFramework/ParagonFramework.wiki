Ermöglicht das Setzen der zu verwendenden Rolle eines Benutzers.

### Anmerkungen
Die Methode ```Zend_Session::destroy()``` darf nicht aufgerufen werden, weil es dann nicht möglich ist, die Rolleneinstellungen zu speichern.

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
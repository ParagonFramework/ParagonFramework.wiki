Ermöglicht die Abfrage aller Berechtigungen eines Benutzers.

### Methodensignatur
```php
/**
 * Returns an array of all permissions the user has.
 * @return array
 */
public function getPermissions()
```

### Anwendungsbeispiel
```php
$user = ZendAuth::getIdentity();
$permissions = $user->getPermissions();

foreach ($permissions as $perm) {
    doSomething($perm);
}
```

### Siehe auch
* [User](ParagonFramework_Models_User)
* [User::hasPermission()](User-hasPermission)
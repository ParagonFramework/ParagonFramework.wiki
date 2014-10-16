Ermöglicht die Abfrage, ob eine einzelne Berechtigung für einen Benutzer gesetzt ist.

### Methodensignatur
```php
/**
 * Checks if the user has the permission $perm. If the permission does not exists an exception is thrown.
 * @param string $perm
 *
 * @return bool
 * @throws ParagonFramework_Exception_PermissionException
 */
public function hasPermission($perm)
```

### Anwendungsbeispiel
```php
$user = ZendAuth::getIdentity();
$qrCodes = $user->hasPermission("qr_codes");
```

### Siehe auch
* [User](ParagonFramework_Models_User)
* [User::getPermissions()](User-getPermissions)
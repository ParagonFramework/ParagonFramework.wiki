Übernimmt Usernamen und Passwort. Die interne Variable des Passworts wird mit dem Hash des eigentlichen Passwortes laut Pimcore_Tool_Authentication::getPasswordHash($username, $password) belegt.

### Methodensignatur
```php
/**
 * @param $username
 * @param $password
 */
public function __construct($username, $password)
```

### Anwendungsbeispiel
```php
$username = "user";
$password = "passme";
$user = new ParagonFramework_Models_User($username, $password);
```
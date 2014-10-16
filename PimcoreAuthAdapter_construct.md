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

Handhabt die Weiterleitung des Users zwischen den Pages. Wenn keine gültige Session für den User vorhanden ist, wird er auf die Login-Seite verwiesen. Ansonsten kann die gewünschte Seite geladen werden.

### Methodensignatur
```
/**
 * get called from Zend before other method or action calls
 * checks if the session is valid otherwise redirects to login page
 */
public function init()
```

### Siehe auch
* [ParagonFramework_Models_User](ParagonFramework_Models_User)
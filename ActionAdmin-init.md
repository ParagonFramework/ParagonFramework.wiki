Handhabt die Weiterleitung des Users zwischen den Pages. Wenn keine gültige Session für den User vorhanden ist, wird er auf die Login-Seite verwiesen. Ansonsten kann die gewünschte Seite geladen werden.

### Methodensignatur
```php
/**
 * get called from Zend before other method or action calls
 * checks if the session is valid otherwise redirects to login page
 */
public function init()
```
### Siehe auch
* [ParagonFramework_Controller_ActionAdmin](ParagonFramework_Controller_ActionAdmin)
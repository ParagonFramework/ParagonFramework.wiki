### Description

Der AuthProvider dient dazu, um: 
* zu prüfen ob eine gültige Session existiert
  * ja: Benutzer kann auf die ihm erlaubten Seiten (über Permissions definiert) zugreifen
  * nein: Benutzer muss sich einloggen und der Adapter verwaltet die Prüfung auf einen gültigen Login. Wenn der Login gültig ist, so wird eine Session angelegt.

### Methods

#### [AuthProvider::__construct($username, $password)](PimcoreAuthAdapter_construct)

Übernimmt die Parameter in lokale Variablen, um den Authentifizierungsvorgang durchführen zu können.

#### [AuthProvider::getUserObject($pimcoreUser)](AuthProvider_getUserObject)


#### [AuthProvider::authenticate()](PimcoreAuthAdapter_authenticate)

Es wird geprüft, ob der aktuelle User gültig ist.

### Example
```php
$username = $this->getRequest()->getParam('username', '');
$password = $this->getRequest()->getParam('password', '');

$authAdapter = new AuthProvider($username, $password);
$auth = Zend_Auth::getInstance();
$result = $auth->authenticate($authAdapter);

if (!$result->isValid())
{
    // forward for invalid login
    $this->forward("index", "login", "ParagonFramework", array("message" => "Invalid username or password"));
}
else
{
    // forward for valid login
    $this->redirect("/plugin/ParagonFramework/index/index");
 }
```

### See also
* [ParagonFramework_LoginController](ParagonFramework_LoginController)
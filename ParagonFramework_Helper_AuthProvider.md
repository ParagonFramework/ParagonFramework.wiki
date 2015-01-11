### Description

The AuthProvider is used to: 
* check if a valid session exists
  * if a valid session exists: user can access pages he has permissions for
  * otherwise: user has to log in and the adapter checks if the login was successful&mdash;in this case a session is created.

### Methods

#### [AuthProvider::__construct($username, $password)](AuthProvider_construct)

Parameters are used for authentication.

#### [AuthProvider::getUserObject($pimcoreUser)](AuthProvider_getUserObject)

Private method used by authenticate.

#### [AuthProvider::authenticate()](AuthProvider_authenticate)

This method checks if the current user is valid.

### Example
```php
$username = $this->getRequest()->getParam("username", "");
$password = $this->getRequest()->getParam("password", "");

$authAdapter = new AuthProvider($username, $password);
$auth = Zend_Auth::getInstance();
$result = $auth->authenticate($authAdapter);

if (!$result->isValid())
{
    // forward for invalid login
    $this->forward("index", "login", "ParagonFramework",
                   array("message" => "Invalid username or password"));
}
else
{
    // forward for valid login
    $this->redirect("/plugin/ParagonFramework/index/index");
 }
```

### See also
* [ParagonFramework_LoginController](ParagonFramework_LoginController)
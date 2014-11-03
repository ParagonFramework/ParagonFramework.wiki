Tries to get a user by the username an the password provided via the constructor. If no valid user object exists Zend_Auth_Result(Zend_Auth_Result::FAILURE, null) is returned. Otherwise a Paragon Framework user object will be stored in the session.

### Signature
```php
/**
 * @return Zend_Auth_Result
 */
public function authenticate()
```

### Example
```php
$authAdapter = new PimcoreAuthAdapter($username, $password);
$auth = Zend_Auth::getInstance();
$result = $auth->authenticate($authAdapter);
```

### See also
* [ParagonFramework_Helper_AuthProvider](ParagonFramework_Helper_AuthProvider)
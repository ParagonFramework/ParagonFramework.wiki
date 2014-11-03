Der User wird über den Usernamen ermittelt. Wenn die Abfrage jedoch null liefert, so wird ein neues  Zend_Auth_Result(Zend_Auth_Result::FAILURE_IDENTITY_NOT_FOUND, null) zurückgegeben.
Es wird das ermittelte mit dem Hash des berechneten Passwortes verglichen. In den folgenden Fällen wird das angegebene Element zurückgegeben:
 * Erfolgreich: Zend_Auth_Result(Zend_Auth_Result::SUCCESS, $userobject) wobei $userobject einem Objekt der Klasse User mit allen gesetzten Parametern entspricht
 * Fehler: Zend_Auth_Result(Zend_Auth_Result::FAILURE_CREDENTIAL_INVALID, null)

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
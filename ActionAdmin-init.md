Redirects to the login page if the authentication failed or not valid session exists. Otherwise the requested page will be loaded.

### Signature
```php
/**
 * Gets called from Zend before other methods or actions are called.
 * Checks if the session is valid, otherwise redirects to login page.
 */
public function init()
```
### See also
* [ParagonFramework_Controller_ActionAdmin](ParagonFramework_Controller_ActionAdmin)
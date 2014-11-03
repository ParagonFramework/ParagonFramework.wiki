This method is used by the [User](ParagonFramework_Models_User) class to gain data from pimcore. It is called when the user tries to login (by [authenticate](AuthProvider_authenticate) method).

If the login is successful, all important information like ID, password, roles and permissions are stored in a new user object. This user object is saved in the session.

### Signature
```php
private function getUserObject($pimcoreUser)
```

### See also
* [ParagonFramework_Helper_AuthProvider](ParagonFramework_Helper_AuthProvider)
* [ParagonFramework_Models_User](ParagonFramework_Models_User)
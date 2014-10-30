### Description

* Provides access to user-specific data (ID, username, password, e-mail, permissions etc.)
* Uses implementation of [PimcoreAuthAdapter](PimcoreAuthAdapter) to gain data

### Methods

#### [Getters](User-Getters)

#### [ParagonFramework_Models_User::getPermissions()](User-getPermissions)

Returns all permissions of the user.

#### [ParagonFramework_Models_User::hasPermission($perm)](User-hasPermission)

Checks if the user has a specific permission.

#### [ParagonFramework_Models_User::getRole()](User-getRole)

Returns the current role of the user.

#### [ParagonFramework_Models_User::setRole($role)](User-setRole)

Changes the current role of the user.

#### [ParagonFramework_Models_User::getUser()](User-getUser)

Returns the current Zend identity.

#### Not implemented

#### [ParagonFramework_Models_User::getRightsByProduct(Product)](User-getRightsByProduct)

eher getRightsByObject(), eventuell auch getRightsForProductsByCategory()

#### [ParagonFramework_Models_User::getProductsByRole(Role)](User-getProductsByRole)

### See also
* [PimcoreAuthAdapter](PimcoreAuthAdapter)
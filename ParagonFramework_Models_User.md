### Beschreibung

* Abfragen von benutzerspezifischen Daten (ID, Nutzername, Passwort, E-Mail, Berechtigungen etc.)
* Benutzt Implementierungen von [PimcoreAuthAdapter](PimcoreAuthAdapter), um Daten zu ermittelt.

### Methoden

#### [Getters](User-Getters)

#### [ParagonFramework_Models_User::getPermissions()](User-getPermissions)

Ermöglicht die Abfrage aller Berechtigungen eines Benutzers.

#### [ParagonFramework_Models_User::hasPermission($perm)](User-hasPermission)

Ermöglicht die Abfrage, ob eine einzelne Berechtigung für einen Benutzer gesetzt ist.

#### [ParagonFramework_Models_User::getRole()](User-getRole)

Ermöglicht die Abfrage der aktuell ausgewählten Rolle eines Benutzers (aus Datenbank/Cookies).

#### [ParagonFramework_Models_User::setRole($role)](User-setRole)

Ermöglicht das Setzen der zu verwendenden Rolle eines Benutzers.

#### [ParagonFramework_Models_User::getUser()](User-getUser)

Liefert die aktuelle Zend-Identität.

#### Noch nicht implementiert

#### [ParagonFramework_Models_User::getRightsByProduct(Product)](User-getRightsByProduct)

eher getRightsByObject(), eventuell auch getRightsForProductsByCategory()

#### [ParagonFramework_Models_User::getProductsByRole(Role)](User-getProductsByRole)

### Siehe auch
* [PimcoreAuthAdapter](PimcoreAuthAdapter)
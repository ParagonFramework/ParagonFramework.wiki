# Tasks

## PHP

### [User::getImage()](User-Getters) returns string - TT: 1H ~

Ursprünglich *getUserImage()*

Eine Funktion, die das Benutzerbild (als URL?) zurückgibt. Anpassung im Wrapper beachten.

### [User::getRole()](User-getRole) returns Role - TT: 1H  ✓

Gibt die Rolle zurück die entweder in den Cookies gespeichert ist, oder die erste in der Datenbank

### [User::setRole(Role.ID)](User-setRole) returns bool - TT: 2H  ✓

Überprüft ob der Benutzer diese Rolle noch hat (lange Inaktivität & relog) und in den Cookies speichern

### [User::getProductsByRole(Role)](User-getProductsByRole) returns array - TT: 4H

Gibt die Produkte in einem Array für die jeweilige Rolle zurück, die noch nicht alle Eigenschaften ausgefüllt haben. (auf Standardwert prüfen)

### TODO-Liste dynamisch an Array anpassen - TT: 8H
Passt die TODO-Liste dynamisch an das Array an, das übergeben wird (kommt von getProductsByRole(Role))

### [User::getPermissions()](User-getPermissions) returns array (rework) - TT: 1H ✓

```php
        $list = new User_Permission_Definition_List();
        $items = $list->load();
        foreach($items as $permissionDefinition) {
            p_r($permissionDefinition->getKey());
        }
```

### [User::getRightsByProduct(Role)](User-getRightsByProduct) returns string[] - TT: 2H

eher getRightsByObject()

Gibt die Rechte "select", "create", "update" und oder "delete" zurück

### [ParagonFramework_Action_Admin](ParagonFramework_Action_Admin) - TT: 2H

Session prüfen: Wenn User angemeldet ist, keine weiteren Aktionen durchführen, wenn nicht, an den LoginController weiterleiten.

### [PIMCore_Wrapper](PIMCore_Wrapper) - TT: 4H ✓

Auf Zend_Auth umprogrammieren [Snippet](page-snippets#zend_auth)

URL des Userbildes feststellen und als Eigenschaft für den User bereitstellen.

### [IndexController](IndexController) - TT: 4H

* CRUD Operations by ProductID

### [IndexController::indexAction()](IndexController-indexAction) returns View - TT: 4H

Dashboard Aufbau 

### [IndexController::getNavigationHTMLAction()](IndexController-getNavigationHTMLAction) returns View - TT: 4H

Navigation anhand der Rolle aufbauen und in die View schreiben

### [IndexController::getContentHTMLAction()](IndexController-getContentHTMLAction) returns View - TT: 2H

Tabelle + Content in View Objekt einfügen

## HTML

### [Aufteilen der Index in templates](Anmerkungen-zum-Aufteilen) - TT: 2H

Navigation auftrennen in NavigationView and ContentView

### Logout - TT: 1H

Redirect zum LoginController/logout

## JS

### [changeRole()](changeRole) - TT: 1H ~

Aufrufen wenn die Rolle geändert worden ist und updateTable sowie updateNavigation aufrufen

### updateTable - TT: 2H

IndexController::getTableHTMLAction() und in DIV stecken

### updateNavigation - TT: 2H

IndexController::getNavigationHTMLAction() und in DIV stecken

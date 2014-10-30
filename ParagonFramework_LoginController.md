### Description
Setzt Parameter vom Controller in die View. Weiters wird die Login Funktion (Username und Passwort Prüfung) erfüllt, sowie beim Logout die Session zerstört und ausgeloggt. Abgeleitet von Pimcore_Controller_Action, Actions werden von diesem aufgerufen.

### Methods

#### LoginController::indexAction()

Sets parameters from the controller into the view.

#### LoginController::loginAction()

Checks username and password from User

#### LoginController::logoutAction()

Signs out the user (clears the current identity from Zend_Auth and destroys the session), then forwards the user to the login page.
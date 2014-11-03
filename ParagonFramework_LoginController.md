### Description
Checks if login is valid and destroys the session when the user logged out. Inherited from Pimcore_Controller_Action, actions are called by super class.

### Methods

#### LoginController::indexAction()

Sets parameters from the controller into the view.

#### LoginController::loginAction()

Checks username and password from User

#### LoginController::logoutAction()

Signs out the user (clears the current identity from Zend_Auth and destroys the session), then forwards the user to the login page.
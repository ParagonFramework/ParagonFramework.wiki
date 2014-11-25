### Description
Prepares the data for the index page.

### Methods

#### ParagonFramework_IndexController::indexAction()

Loads products which have to be edited by the user from pimcore and sets the paginator. Checks for missing fields and sets the status accordingly.

#### ParagonFramework_IndexController::respondWith($json, $contentType = 'text/json')

Sends json response to client. 

#### ParagonFramework_IndexController::columnsAction()

Returns column names and keys.

#### ParagonFramework_IndexController::fetchAction()

Returns data to table in json form.

#### ParagonFramework_IndexController::editAction()

Redirects to the detail view/edit page of a product where it can be edited. The product id must be provided per POST.

#### ParagonFramework_IndexController::errorAction()

Prints an error message.

#### ParagonFramework_IndexController::rolesAction()

Sends the views the user can access to the client.

#### ParagonFramework_IndexController::changeroleAction()

Sets another view and loads the index page or throws an error if the view is not valid.

#### ParagonFramework_IndexController::getProductById($id)

Returns a single product based on the given id.

#### [ParagonFramework_IndexController::createProduct()](IndexController-createProduct)

Creates and saves a product in the pimcore database. Currently added to our product definition&mdash;no different types.

#### Not implemented

#### *ParagonFramework_IndexController::getNavigationHTMLAction()*

#### *ParagonFramework_IndexController::getContentHTMLAction()*
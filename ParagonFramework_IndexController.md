### Description
Prepares the data for the index page.

### Methods

#### ParagonFramework_IndexController::indexAction()

Loads products which have to be edited by the user from pimcore and sets the paginator. Checks for missing fields and sets the status accordingly.

#### ParagonFramework_IndexController::editAction()

Redirects to the detail view/edit page of a product where it can be edited. The product id must be provided per POST.

#### [ParagonFramework_IndexController::getProductById($id)](IndexController-getProductById)

Returns a single product based on the given id.

#### *[ParagonFramework_IndexController::createProduct()](IndexController-createProduct)*

#### Not implemented

#### [ParagonFramework_IndexController::getNavigationHTMLAction()](IndexController-getNavigationHTMLAction)

#### [ParagonFramework_IndexController::getContentHTMLAction()](IndexController-getContentHTMLAction)
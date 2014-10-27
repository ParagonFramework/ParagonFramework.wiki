### Methodensignaturen
```php
/**
 * Returns the name of current the view
 * @return string
 */
public function getName();

/**
 * The select in the config file represents the set of products which are specified 
 * @return array
 */
public function getSelect();

/**
 * The where in the config file represents the clause whether this product has to be edited or not.
 * @return array
 */
public function getWhere();

/**
 * Returns the assosiated Pimcore Product
 * @return array
 */
public function getProduct();

/**
  * Returns the Template Path of this view (default is the plugin folder)
  * @return array
  */
public function getTemplate()
```

### Siehe auch
* [ParagonFramework_ConfigReaderView](ParagonFramework_ConfigReaderView)
### Description

The ConfigReaderView represents a reader for a already specified view (specified at the construction of an instance of this class). It enables you to read properties specified in the config file in a comfortable way.

If the desired view is not available, the ConfigReaderView is null.

### Methods

#### [ConfigReaderView::__construct($name, $product)](ConfigReaderView-__contruct)

#### [Getters](ConfigReaderView-Getters)

### Example
```php        
$configReaderView = $configReader->getViewByViewName($userView);

if($configReaderView == null) {
  $this->redirect($this->getErrorURL());
  return;
}
```

### See also
* [ParagonFramework_ConfigReader](ParagonFramework_ConfigReader)
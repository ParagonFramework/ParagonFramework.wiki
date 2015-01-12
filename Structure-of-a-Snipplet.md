### Structure

##### Location
All snipplets should be in the following location: ```/var/www/website/var/plugins/ParagonFramework/templates```

##### Instance of the object view helper
First of all you need a instance of the object view helper, to translate the snipplet into a HTML form input field. The default name for this is `$ofh `, specified in the file edit.php.

##### Name of the field in the object
This specifies which field of the currently edited object you want to represent with this snipplet. Depending of the type of this field, the right HTML form input field is chosen by the object view helper.

##### Initial value
Because of the many different ways HTML form input fields accept an initial value, this value has to be set individually.

##### Additional parameters
This array contains all the additional parameters that could be set for the desired HTML form input field. If somehow the given parameter does not exists within HTML form input field, it's going to be ignored.

##### Style parameters
Last but not least this array contains all the parameters, which are going to be put into the style section of this HTML form input field. Behavior for unknown parameters is the same as with the additional parameters mentioned above.

The structure of a snipplet without any visual representation HTML tags could look like this:
```php
<?= $ofh->field("myTextareaField","myValue",
        ["rows" => 10,"cols" => 50],["width" => 300,"height" => 120]) ?>
```

### Example
```php
<form class="form-horizontal" role="form"
      action="/plugin/ObjectForm/generic/save/id/<?= $object->getId() ?>">

        <?= $ofh->field("myWYSIWYGField",[
                "width" => 300,
                "height" => 120
        ]) ?>
        
        <?= $ofh->field("myNumericField") ?>
        
        <?= $ofh->field("myTextareaField",[
                "width" => 300,
                "height" => 120
        ]) ?>
        
        <?= $ofh->field("myDateTimeField") ?>

        <?= $ofh->field("myMultiSelectField",[
                "label" => "myMultiSelectField"
        ]) ?>

        <?= $ofh->field("myTimeField") ?>
</form>
```

### See also
* [ParagonFramework_ConfigReader](ParagonFramework_ConfigReader)
* [Structure of the Configuration file] (Structure of the Configuration file)
* [Object View Helper Field Types](Object View Helper Field Types)
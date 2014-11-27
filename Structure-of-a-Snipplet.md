The Config file consists of three parts:
* Instance of the object view helper:
  First of all you need a instance of the object view helper, to translate the snipplet into a html-input form. The default name for this is ```php $ofh ```, specified in the edit.php.
* Name of the field in the object: 
  This specifies which field of the currently editing object you want to represent with this snipplet. Depending of the type of this field, the right html-input form is chosen by the object view helper.
* Initial value:
  Because of the many different ways a html-input form accepts a initial value, this value has to be set individually.
* Additional parameters:
  This array contains all the additional parameters that could be set for the desired html-input form. If somehow the given parameter does not exists with this html-input form, it's going to be ignored.
* Style parameters:
  Last but not least this array contains all the parameters, which are going to be put into the style section of this html-input form. Behavior for unknown parameters is the same as with the additional parameters mentioned above.

The structure of one snipplet should be like this:
```php
<?= 
$ofh->field("myTextareaField","myValue",["rows" => 10,"cols" => 50],["width" => 300,"height" => 120])
 ?>
```

### Example
```json
{
    "Provider": "ParagonFramework_Helper_AuthProvider",
    "Views": {
        "MyObject_ProductView": {
            "Template": "static/templates/MyObject_ProductView",
            "Objects": "Product_Object",
            "Select": [
                "Name",
                "Image"
            ],
            "Where": {
                "status": null
            },
            "Groups": [
                "technical_operator"
            ]
        },
        "MySecondObject_ProductView": {
            "Template": "static/templates/MySecondObject_ProductView",
            "Objects" : "SecondProduct_Object",
            "Select": [
                "Name",
                "ShortDescription"
            ],
            "Where": {
                "GermanTranslation": null
            },
            "Groups": [
                "technical_operator",
                "translator"
            ]
        }
    },
    "Groups": {
        "translator": [
            "user1",
            "user2"
        ],
        "technical_operator": [
            "user1"
        ]
    }
}
```

### See also
* [ParagonFramework_ConfigReader](ParagonFramework_ConfigReader)
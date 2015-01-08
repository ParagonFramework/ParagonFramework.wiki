### Structure
The Config file is located in the following folder: ```/var/www/website/var/plugins/ParagonFramework/```

It consists of three parts:

##### 1. Provider:
  This section defines the desired authentication provider, this could be the provider of ParagonFramework. 
##### 2. Views: 
  Lists the available views for the user of this plugin. The structure of one view should be like this:
```json
"nameOfTheView": {
	"Template": "path/to/the/productView/template",
	"Product": "whichProductShouldBeUsed",
	"Select": [
		"TheDesired",
		"ColumnsOfTheProduct"
	],
	"Where": {
		"TheConditionWhenAProductHasToBeDone": null
	},
	"Groups": [
		"WhichGroupIsThisViewAssosiatedWith"
	]
}
```
##### 3. Groups:
  This defines the available groups and associates the users with the specific groups. So one user could be in several groups and can access all views, which are associated with his groups. The user can switch views after login.
```json
"Groups": {
        "translator": [
            "user1",
            "user2"
        ],
        "technical_operator": [
            "user1"
        ]
    }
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
* [Structure of a Snipplet] (Structure of a Snipplet)
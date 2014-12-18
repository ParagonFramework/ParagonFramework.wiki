### Input

##### Snipplet
```php
<?= $ofh->field("status", $this->product->status) ?>
```

##### HTML
```html
<input type="text" class="form-control" id="objectField-status"
       name="objectField[status]" style="" value="name/finished missing">
```

### Textarea

##### Snipplet
```php
<?= $ofh->field("shortText", $this->product->shortText,
                ["width" => 300, "height" => 120]) ?>
```

### Wysiwyg

##### Snipplet
```php
<?= $ofh->field("description", $this->product->description,
                ["width" => 300, "height" => 120]) ?>
```

### Numeric

##### Snipplet
```php
<?=  ?>
```

### Date

##### Snipplet
```php
<?= $ofh->field("releaseDate", $this->product->releaseDate) ?>
```

### Time

##### Snipplet
```php
<?=  ?>
```

### Datetime

##### Snipplet
```php
<?=  ?>
```

### Checkbox

##### Snipplet
```php
<?= $ofh->field("finished", $this->product->finished) ?>
```

### Image

##### Snipplet
```php
<?= $ofh->field("image", $this->product->image) ?>
```

### Select

##### Snipplet
```php
<?= $ofh->field("manufacturer", $this->product->manufacturer) ?>
```
### Multiselect

##### Snipplet
```php
<?= $ofh->field("features", $this->product->features,
                ["label" => "Smartphone Features"]) ?>
```

### See also
* [Structure of a Snipplet](Structure of a Snipplet)
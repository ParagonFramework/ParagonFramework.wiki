### Input

##### Snipplet
```php
<?= $ofh->field("status", $this->product->status) ?>
```

##### HTML
```html
<input type="text" class="form-control" id="objectField-status"
       name="objectField[status]" style=""
       value="name/finished missing">
```

### Textarea

##### Snipplet
```php
<?= $ofh->field("shortText", $this->product->shortText,
                ["width" => 300, "height" => 120]) ?>
```

##### HTML
```html

```

### Wysiwyg

##### Snipplet
```php
<?= $ofh->field("description", $this->product->description,
                ["width" => 300, "height" => 120]) ?>
```

##### HTML
```html

```

### Numeric

##### Snipplet
```php
<?=  ?>
```

##### HTML
```html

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

##### HTML
```html

```

### Datetime

##### Snipplet
```php
<?=  ?>
```

##### HTML
```html

```

### Checkbox

##### Snipplet
```php
<?= $ofh->field("finished", $this->product->finished) ?>
```

##### HTML
```html

```

### Image

##### Snipplet
```php
<?= $ofh->field("image", $this->product->image) ?>
```

##### HTML
```html

```

### Select

##### Snipplet
```php
<?= $ofh->field("manufacturer", $this->product->manufacturer) ?>
```

##### HTML
```html
<select id="objectField-manufacturer" name="objectField[manufacturer]"
        class="form-control" style="">
    <option value="0">HTC</option>
    <option value="1" selected="">Apple</option>
    <option value="2">Samsung</option>
</select>
```
### Multiselect

##### Snipplet
```php
<?= $ofh->field("features", $this->product->features,
                ["label" => "Smartphone Features"]) ?>
```

##### HTML
```html

```

### See also
* [Structure of a Snipplet](Structure of a Snipplet)
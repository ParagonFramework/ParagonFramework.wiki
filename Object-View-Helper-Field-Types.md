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

![Input - Text](https://scontent-a-vie.xx.fbcdn.net/hphotos-xpf1/v/t1.0-9/10411150_863667126987051_404846657255956750_n.png?oh=97e229941b15c59d610ec745cae237b1&oe=5544AC87)

### Textarea

##### Snipplet
```php
<?= $ofh->field("shortText", $this->product->shortText,
                ["width" => 300, "height" => 120]) ?>
```

##### HTML
```html
<textarea class="form-control" id="objectField-shortText"
    name="objectField[shortText]" width="300" height="120"
    style="">Lorem ipsum...</textarea>
```

### Wysiwyg

##### Snipplet
```php
<?= $ofh->field("description", $this->product->description,
                ["width" => 300, "height" => 120]) ?>
```

##### HTML
```html
<div id="cke_objectField-description" class="cke_1 cke ..." ...>
```

### Numeric

##### Snipplet
```php
<?= $ofh->field("batteryHours", $this->product->batteryHours,
                ["min" => 0, "max" => 10]) ?>
```

##### HTML
```html
<input type="number" class="form-control"
       id="objectField-batteryHours"
       name="objectField[batteryHours]"
       min="0" max="10" style="" value="2" checked="">
```

### Date

##### Snipplet
```php
<?= $ofh->field("releaseDate", $this->product->releaseDate) ?>
```

##### HTML
```html
<div class="col-sm-4">
    <div class="input-group date">
        <input type="date" class="form-control"
               id="objectField-releaseDate"
               name="objectField[releaseDate]"
               style="" value="2014-09-19">
        <span class="input-group-addon">
            <span class="glyphicon glyphicon-calendar"></span>
        </span>
    </div>
</div>
```

### Time

##### Snipplet
```php
<?= $ofh->field("timeForUpdates",
                $this->product->timeForUpdates) ?>
```

##### HTML
```html
<div class="input-group date">
    <input type="time" class="form-control"
           id="objectField-timeForUpdates"
           name="objectField[timeForUpdates]"
           style="" value="00:00">
    <span class="input-group-addon">
        <span class="glyphicon glyphicon-calendar"></span>
    </span>
</div>
```

### Datetime

##### Snipplet
```php
<?= $ofh->field("annoucedDateTime",
                $this->product->annoucedDateTime) ?>
```

##### HTML
```html
<div class="form-group">
    <label for="objectField-annoucedDateTime"
           class="col-sm-2 control-label">
        annoucedDateTime
    </label>
    <div class="col-sm-4">
        <div class="input-group date">
            <input type="date" class="form-control"
                   id="objectField-annoucedDateTime"
                   name="objectField[annoucedDateTime][]"
                   style="" value="1970-01-01">
            <span class="input-group-addon">
                <span class="glyphicon glyphicon-calendar"></span>
            </span>
        </div>
    </div>
    <div class="col-sm-4">
        <div class="input-group date">
            <input type="time" class="form-control"
                   id="objectField-annoucedDateTime"
                   name="objectField[annoucedDateTime][]"
                   style="" value="00:00">
            <span class="input-group-addon">
                <span class="glyphicon glyphicon-calendar"></span>
            </span>
        </div>
    </div>
</div>
```

### Checkbox

##### Snipplet
```php
<?= $ofh->field("finished", $this->product->finished) ?>
```

##### HTML
```html
<div class="checkbox">
    <label>
        <input type="hidden" name="objectField[finished]"
               value="0">
        <input type="checkbox" id="objectField-finished"
               name="objectField[finished]"
               value="1" style="">
        finished
    </label>
</div>
```

### Image

##### Snipplet
```php
<?= $ofh->field("image", $this->product->image) ?>
```

##### HTML
```html
<div class="col-sm-2">
    <img src="/iphone6.png" width="100%">
</div>
<div class="col-sm-8">
    <input type="file" class="form-control"
           id="objectField-image" name="objectField[image]"
           style="" value="/iphone6.png">
</div>
```

### Select

##### Snipplet
```php
<?= $ofh->field("manufacturer", $this->product->manufacturer) ?>
```

##### HTML
```html
<select id="objectField-manufacturer"
        name="objectField[manufacturer]"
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
<select id="objectField-features"
        name="objectField[features][]"
        class="form-control" style=""
        multiple="" multiselect="">
    <option value="0">Changeable battery</option>
    <option value="1" selected="">4G</option>
    <option value="2" selected="">NFC</option>
    <option value="3" selected="">Big Screen</option>
</select>
```

### See also
* [Structure of a Snipplet](Structure of a Snipplet)
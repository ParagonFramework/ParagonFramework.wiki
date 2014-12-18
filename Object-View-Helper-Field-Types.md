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

##### Screenshot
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
    style="">Hallo hier bin ich</textarea>
```

##### Screenshot
![Textarea](https://fbcdn-sphotos-b-a.akamaihd.net/hphotos-ak-xap1/v/t1.0-9/156000_863667156987048_8656994698581093160_n.png?oh=1325cc7f201e9c6c10a120461b5aad5a&oe=5541FC70&__gda__=1426189965_531586499e134aa1b5531c60c0610320)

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

##### Screenshot
![WYSIWYG](https://fbcdn-sphotos-g-a.akamaihd.net/hphotos-ak-xap1/v/t1.0-9/10846081_863667180320379_306182206485153193_n.png?oh=9560e698c23b43d4e47f12d944a93a8b&oe=5509AE18&__gda__=1430139729_1093cb86f41d4f4f277238872ef79bb6)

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

##### Screenshot
![Input - Numeric](https://scontent-b-vie.xx.fbcdn.net/hphotos-xpa1/v/t1.0-9/10847932_863667140320383_9025922162784192712_n.png?oh=7be2928cc6b503260e7487f01f122d68&oe=554468E2)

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

##### Screenshot
![Date](https://scontent-a-vie.xx.fbcdn.net/hphotos-xpf1/v/t1.0-9/1441261_863667103653720_8374719559437055616_n.png?oh=1dee07b62f732b8e575fb5b570110566&oe=550732AE)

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

##### Screenshot
![Time](https://scontent-a-vie.xx.fbcdn.net/hphotos-xap1/v/t1.0-9/10846057_863667163653714_1544586122476134058_n.png?oh=25dd564b5b8367bdf59a77f98a125031&oe=55042425)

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

##### Screenshot
![DateTime](https://fbcdn-sphotos-e-a.akamaihd.net/hphotos-ak-xap1/v/t1.0-9/s720x720/10410638_863667110320386_6264311517142022609_n.png?oh=f0c4208ca0503b9a79f35d3dd3ab85a1&oe=55459EE1&__gda__=1426141375_234ec98b36740e6ba68a3739f22e30b8)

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

##### Screenshot
![Checkbox](https://scontent-b-vie.xx.fbcdn.net/hphotos-xpf1/v/t1.0-9/10393942_863667093653721_4096925008069677326_n.png?oh=9c2d184430387837c49c6e4d914ce5dc&oe=55453EB0)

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

##### Screenshot
![Image](https://fbcdn-sphotos-g-a.akamaihd.net/hphotos-ak-xfp1/v/t1.0-9/10409671_863667116987052_8996460175193589756_n.png?oh=3209a5fc7cd1a8bcd4aa759516750cf2&oe=5504E8D4&__gda__=1426947165_9a87d3f5dd6650e554cb49d59513443f)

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

##### Screenshot
![Select](https://scontent-b-vie.xx.fbcdn.net/hphotos-xpf1/v/t1.0-9/10382148_863667146987049_1239509048709812152_n.png?oh=bf388bdb7e4c1acab6a50edcf65045f3&oe=55041EC4)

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

##### Screenshot
![Multiselect](https://fbcdn-sphotos-d-a.akamaihd.net/hphotos-ak-xpf1/v/t1.0-9/10385580_863667133653717_5745313766259342206_n.png?oh=79d3ab8955308b0da6f5b3f3b1c3bdda&oe=5544515C&__gda__=1427016502_be450cf66fbceb41b92105f2ebebd837)

### See also
* [Structure of a Snipplet](Structure of a Snipplet)
A brief list of best practices we try to adhere to.

## Cache your selectors

```javascript
// Bad
$(this).css('color', 'blue');
$(this).width('100px');
$(this).height('100px');

// Good
var $box = $(this);

$this.css('color', 'blue');
$this.width('100px');
$this.height('100px');

```

## Use Chaining
The above code got better using caching, but let's take it step further

```javascript
var $box = $(this);

// Bad (I know we said this was good above :) )
$this.css('color', 'blue');
$this.width('100px');
$this.height('100px');

// Good
$this
    .css('color', 'blue')
    .width('100px')
    .height('100px');

```

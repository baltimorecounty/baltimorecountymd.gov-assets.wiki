## Style Guide
As to not reivent the wheel, we use the [Airbnb Style Guide](https://github.com/airbnb/javascript) with some slight modifications which can be seen below.

### Patterns
Keeping concept of [SOLID](https://medium.com/@cramirez92/s-o-l-i-d-the-first-5-priciples-of-object-oriented-design-with-javascript-790f6ac9b9fa) in mind, use the [revealing module pattern](https://addyosmani.com/resources/essentialjsdesignpatterns/book/#revealingmodulepatternjavascript) when writing javascript.

```javascript
//Depends on the bc namespacer utility
namespacer('baltimoreCounty.folder');

baltimoreCounty.folder.module = (function (externalModuleAlias) {
  function doSomething() {
    //...do something
  }

  function init() {
    doSomething();
  }

  return {
    init: init
  };
})(externalModuleIdentifier);

// On Dom Read
$(function () {
  //Initialize your module
  baltimoreCounty.folder.module.init();
});
```
**Note**: namespacer can be found [here](https://github.com/baltimorecounty/baltimorecountymd.gov-assets/blob/integration/js/utility/namespacer.js)

## Styles
Some of our styles differ from Airbnb, follow this section below

## Ternaries
Ternaries should match the following format:

```javascript
const myTest = isDog
  ? "You are greatest animal in the world"
  : "You are not a dog and that's ok";
```

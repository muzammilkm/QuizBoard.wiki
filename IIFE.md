# IIFE : Immediately-invoked function expression

### Basic Syntax
```javascript
(function () {
    // All your code goes here
})();
```
We will IIFE to write our controller's.

### Sample Controller
```javascript
(function (angular) {
    // Function define the controller
    function sampleController($scope){
        // Define your model & functions.
    }
    
    // Registering the controller with "app" module
    angular
        .module("app")
        .controller("sampleController", ["$scope", sampleController]);
})(angular);
```
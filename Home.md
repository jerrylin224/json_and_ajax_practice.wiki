# In this wiki I record some concepts I believe is worth memorizing

## JSON.parse()
Help you convert JSON string to JSON object or value

## XMLHttpRequest
Used to send HTTP request, often be used to do ajax effect.

### How to use?
If we want to do AJAX effect by pure js, we can 
1. Create a new XMLHttpRequest
2. Use open() and send() method to specify the request and send to the server
```javascript
var weatherConditions = new XMLHttpRequest();

weatherConditions.open('GET', conditionsPath, true);
weatherConditions.send();
```
![Check this image from w3cschool for more detail about open() and send() method](http://www.createyourownlives.com/wp-content/uploads/屏幕截图-2017-04-24-16.04.58.png)

## .onload()
When certain object is loaded, execute the call back function

## innerHTML and src
When you want to change(or insert) the html or src attribute to certain element, you can use innerHTML and src to do it.
But if you use jQuery, `$("the-element").html` and `$("the-element").attr("src", "url")` can solve the problems.
```javascript
// if you want to insert html
document.getElementById('location').innerHTML = "<p>test</p>"

// if you want to insert src 
document.getElementById('image').src = "http://www.example.example.png"
```
# Do You Have Style?

**C**ascading **S**tyle **S**heets (CSS) are used to... style HTML.

There are three ways to use CSS with your webpage.

## In-line Styling

Typical use of inline CSS:

```` HTML
<!DOCTYPE html>
<html>
  <head></head>
  <body>
    <h1 style="color:red;">This heading will be red.</h1>
  </body>
</html>
````

## Internal Styling

Typical use of internal CSS:

```` HTML
<!DOCTYPE html>
<html>
  <head>
    <style>
      h1 {color: red;}
    </style>
  </head>
  <body>
    <h1>This heading will be red.</h1>
  </body>
</html>
````

## External Styling

Typical use of external CSS:

```` HTML
<!DOCTYPE html>
<html>
  <head>
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>
    <h1>This heading will be red.</h1>
  </body>
</html>
````

styles.css:

```` CSS
h1 {
color: red;
}
````

# Google is Your Friend!

Use the internet to your advantage - no coder can memorize every rule in any programming or markup language. Therefore many reference sites have been created just to help *you*, the awesome coder, out:

* [Stack Overflow](https://stackoverflow.com/)
* [Mozilla Developer Network](https://developer.mozilla.org/en-US/)
* [W3Schools](https://www.w3schools.com/)

This is known as the "Read-Search-Ask" method. If you are unable to achieve the right results with your code, you should first:

1. Read the code that you wrote for any silly mistakes
2. Search sites, such as Stack Overflow, using your favorite search engine for the solution
3. Ask your peers or a forum like Stack Overflow for the answer

# Further Information

For more information on CSS, please visit [the CSS Course on TutorialsPoint](https://www.tutorialspoint.com/css/css_quick_guide.htm). [CSS Diner](https://flukeout.github.io/) is a free online game used to introduce basic and advanced CSS concepts in a fun way.

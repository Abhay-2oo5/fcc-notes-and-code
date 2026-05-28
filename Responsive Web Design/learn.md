# Learning Notes
1. We use this symbol '/' defines closing tag and main header is ``<h1>``.

2. ``<p> </p>`` this is used for paragraph.

3. The link element used to link to external resource like spreadsheet and site icons. here is basic syntax for it.
``<link rel="stylesheet" href="./styles.css" />``

4. The link element should be placed inside the head element as seen in the following example:

5. here is example 
```
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width initial-scale=1.0" />
    <title>Examples of the link element</title>
    <link rel="stylesheet" href="./styles.css" />
</head>
```
6. A favicon, which is short for favorite icon, is a small icon typically displayed in the browser tab next to the site title. A lot of websites will use a favicon to display their brand icon. example 
```
<link rel="icon" href="favicon.ico" />
```
7. biolerplat is an example of template where it saves our time and helps ensure your pages are set up properly. Here is an example:
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta
       name="viewport"
       content="width=device-width, initial-scale=1.0" />
    <title>freeCodeCamp</title>
    <link rel="stylesheet" href="./styles.css" />
  </head>
  <body>
  </body>
</html>
```

8. Your site's metadata, contained in meta elements, has details about things like character encoding, and how websites like Twitter should preview your page's link.

9.  title element, determines the text that appears in the browser tab or window

10. The body section is where all your content goes:
```
<body>
  <h1>I am a main title</h1>
  <p>Example paragraph text</p>
</body>
```
11. Whats is Boilerplate required why is it necessory?
 It ensures your pages are structured correctly and work well across different browsers.

## What Is UTF-8 Character Encoding, and Why Is It Needed?
1. UTF-8, or UCS Transformation Format 8, is a standardized character encoding widely used on the web.

2. Here is an example of using the meta element with the charset attribute to set the character encoding to UTF-8:
```
<meta charset="UTF-8" />
```
3. Here is an extended code example of using the UTF-8 character encoding:
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Examples of the UTF-8 encoding</title>
  </head>
  <body>
    <p>Café</p>
  </body>
</html>
```

4. For each new project we create, you should include this meta element with the charset attribute set to UTF-8.

5. we can anchor an element to turn text into a link. other type of content can also be turned into a link by wrapping it in anchor tags.
```
<a href="example-link">
  <img src="image-link.jpg" alt="A photo of a cat.">
</a>
````

6. The section element is used to define sections in a document, such as chapters, headers, footers, or any other sections of the document. 
```
<section>
  <h2>Section Title</h2>
  <p>Section content...</p>
</section>
```

7. ```<ul></ul>``` elements stands for unordered list. and ```<li></li>``` stands for list.

8. The figure element represents self-contained content and will allow you to associate an image with a caption.

Nest the image you just added within a figure element.
```
<figure>
  <img src="image.jpg" alt="A description of the image">
  <figcaption>A cute cat</figcaption>
</figure>
```

9. ```<em></em>``` element used to emphasizes.

10. ```<ol></ol>``` element used for ordered list.

11. ```<strong></strong>``` element used for bold text.

12. The footer element is used to define a footer for a document or section. A footer typically contains information about the author of the document, copyright data, links to terms of use, contact information, and more.
```
<footer></footer>
```

13. ```<head></head>``` The head element is used to contain metadata about the document, such as its title, links to stylesheets, and scripts. Metadata is information about the page that isn't displayed directly on the page.

14. ```<title></title>``` used for adding title at top.

15. s
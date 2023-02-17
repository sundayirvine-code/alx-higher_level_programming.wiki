HTML - HyperText Markup Language  
It is a markup language used for creating and structuring content on the web  
It provides a set of markup tags and attributes that can be used to define the layout and content of a web page.  
HTML documents are structured as a tree of elements, where each element is enclosed by a start tag and an end tag, and can contain other elements and text content.  
Some common HTML elements include headings, paragraphs, lists, images, links, and forms.   
Web browsers use HTML to render web pages, interpreting the markup and displaying the content and layout as specified by the HTML document  
HTML can also be combined with other web technologies like CSS (Cascading Style Sheets) and JavaScript to create dynamic and interactive web pages. 

### HTML ELEMENTS  
In HTML, elements are the building blocks of web pages, and they are used to define the structure and content of a web page.  
Elements consist of a start tag, content, and an end tag. The start tag is enclosed in angle brackets, and the end tag is enclosed in angle brackets with a forward slash preceding the element name.  
For example, the following code defines an HTML element that creates a paragraph:  

```HTML
<p>This is a paragraph.</p>
```  

In this code, the start tag is `<p>`, the content is "This is a paragraph.", and the end tag is `</p>`.   
Here is a list of some common HTML elements:  
   
- Headings: `<h1>, <h2>, <h3>, <h4>, <h5>, <h6>`
- Paragraphs: `<p>`
- Links: `<a>`
- Images: `<img>`
- Lists: `<ul>, <ol>, <li>`
- Tables: `<table>, <tr>, <th>, <td>`
- Forms: `<form>, <input>, <select>, <textarea>, <button>`
- Divisions: `<div>`
- Spans: `<span>`
- Sections: `<section>`
- Articles: `<article>`
- Headers: `<header>`
- Footers: `<footer>`
- Navigation menus: `<nav>`
- Multimedia: `<audio>, <video>`   

### ATTRIBUTES  
Attributes are properties used to provide additional information about an element or to modify its behavior.  
Attributes are specified within the opening tag of an element, and they consist of a name and a value, separated by an equal sign and enclosed in quotes.   

```html
<img src="image.jpg" alt="An example image">
```  

In this example, the `img` element creates an image, and it has two attributes: `src` and `alt`. The src attribute specifies the URL of the image file, while the alt attribute provides alternative text that is displayed if the image cannot be loaded or if it is inaccessible to users.  
Some common attributes used in HTML include:
- `id`: A unique identifier for the element, which can be used for 
  scripting or styling purposes.
- `class`: A space-separated list of classes that can be used to apply 
  styles to the element.
- `style`: Inline styles that are applied to the element, using CSS 
  syntax.
- `href`: The URL of a link.
- `src`: The URL of an image or other media file.
- `alt`: Alternative text for an image.
- `title`: A tooltip that is displayed when the user hovers over the 
  element.
- `height`: Sets the height of the element.
- `name`: Specifies the name of the element, which can be used for --- 
  scripting purposes.
- `value`: Specifies the value of the element, such as the value of a 
  form input field.
- `placeholder`: Provides placeholder text for form input fields.
- `checked`: Sets the initial checked state of a checkbox or radio 
  button.
- `disabled`: Disables the element, making it unselectable or 
  unclickable.
- `readonly`: Specifies that the element is read-only and cannot be 
  edited by the user.  

### DOCUMENT STRUCTURE  
HTML documents are plain text documents saved with an .html file extension  
All HTML documents have a required structure that includes the following declaration and elements: <!DOCTYPE html>, <html>, <head>, and <body>.  
The <!DOCTYPE html> declaration is used to indicate that the document is written in HTML5, and it helps the browser to render the document correctly.  
The <html> element is used to enclose the entire HTML document, and it contains two child elements: <head> and <body>.  
The <head> element is used to provide metadata about the document, such as the title, description, and keywords. It can also contain links to external stylesheets and scripts, as well as other meta tags.  
The <body> element is used to enclose the main content of the document, including text, images, links, and other HTML elements. This is the part of the document that is visible in the browser window.  
Here is a basic outline of the structure of an HTML document:  

```HTML
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>Page Title</title>
  </head>
  <body>
    <!-- page content goes here -->
  </body>
</html>
```    

#### Self-Closing Elements  
Self-closing elements in HTML are those elements that do not require a closing tag, and instead use a self-closing tag to indicate the end of the element. These elements are used to insert images, line breaks, input fields, and other types of content that do not require a closing tag.   
- `<br>`: Inserts a single line break
- `<embed>`:  used to embed multimedia content, such as audio or 
  video, into an HTML document. 
- `<hr>` : Inserts a horizontal line
- `<img>` :  used to insert images into an HTML document.
- `<input>`: Creates an input field for a form
- `<link>` :  Links to an external stylesheet or script
- `<meta>` : Provides metadata about the document, such as the 
  character encoding and keywords
- `<param>` :  used in conjunction with the `<object>` element to 
  provide parameters for embedded content
- `<source>` : used to specify alternative versions of media content, 
  such as audio or video, for different browsers and devices.
- `<wbr>` : used to specify a word break opportunity in a block of 
  text. It indicates a point at which a line break may be inserted if 
  necessary to avoid breaking a word in an awkward or unreadable way.
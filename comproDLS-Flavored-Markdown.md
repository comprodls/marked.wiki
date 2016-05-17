comproDLS Markdown is based on GFM (Github Flavored Markdown) and supports all standard elements/markup in GFM. For details, examples and guides refer to https://guides.github.com/features/mastering-markdown/. 

The following sections document the additional markup elements added specifically for comproDLS.
* Youtube videos
* Metadata
* Interactive code 
* Equations (Mathml)

## 1. Youtube videos
While youtube URLs can be added via standard GFM links ```[Video Title](http://youtube/link)```, this markup enables embedding of inline video widgets (in place). The new grammar is a simple extension of GFM *link* markup.

**Markdown Grammar**
```{video-youtube}[Video Title](http://youtube/link)```

**Example** 
```{video-youtube}{'Intro to Variables'} https://www.youtube.com/watch?v=chiCqftYf4o```

**HTML Translation**
```html
<iframe src="https://www.youtube.com/watch?v=chiCqftYf4o" 
        frameborder="0" 
        allowfullscreen>
</iframe>
```

## 2. Metadata
Allows comproDLS metadata tags to be embedded inline. These tags processed during run time to apply special rules. The new grammar is a simple extension of GFM *quote* markup.

**Markdown Grammar**
```> - [meta] key:value```

Supported keys:values
 - tag-type:video
 - tag-type:text

Note: Type defaults to `text` for all other values if key is `tag-type` 

**Example** 
```> - [meta] tag-type:video```

**HTML translation**
```html
<i class="fa fa-2x fa-play-circle-o"></i>
```

## 3. Interactive Code
Enables embedding of interactive code (in-place) widgets. 

**Markdown Grammer**
```
.......triple-backquote....
[interactive]
/*rest of the code*/
.......triple-backquote....

```
 
**Example**

``` python
.......triple-backquote....
[interactive]
var = 100
if var > 50:
   print "value greater than 50"
   print var
else:
   print "value less than 50"
   print var
.......triple-backquote....
```

**HTML Translation**
```html
<pre class="code-interactive">
  <code class="lang-python">
    var = 100
    if var > 50:
        print "value greater than 50"
        print var
    else:
        print "value less than 50"
        print var
  </code>
</pre>
```

**Javascript Helper**

Plugin - https://github.com/comprodls/libs-frontend-pythoneditor
```javascript
$('.python_editor').pythonEditor({
  type : 'interactive',
  readOnly: true,
  width : 600,
  height : 500
});
```

## 4. Mathematical equations (MathML)
Enables embedding of MathML equations. 

**Markdown Grammer**
```
.......triple-backquote....
[math]
/*rest of the code*/
.......triple-backquote....

```
 
**Example**

``` 
.......triple-backquote....
[math]
<math> 
  <menclose notation="radical">
    <mi> x </mi>
    <mo> + </mo>
    <mi> y </mi>
  </menclose>
</math>
.......triple-backquote....
```

**HTML Translation**
```html
<div class="code-math">
  <math> 
     <menclose notation="radical">
        <mi> x </mi>
        <mo> + </mo>
        <mi> y </mi>
     </menclose>
   </math>
</div>
```

**Javascript Helper**

Plugin - https://www.mathjax.org/

## 5. Youtube videos (verison-2)
While youtube video widgets can be added via [**rule 1**](https://github.com/comprodls/marked/wiki/comproDLS-Flavored-Markdown#1-youtube-videos) mentioned above, this markup enables embedding of inline video widgets in structured format. The new grammar is a simple extension of above mentioned rule.

**Markdown Grammar**
```{video-youtube} {Video Title} {Video Description} http://youtube/link```

**Example** 
```
{video-youtube}{Intro to Variables}
{All JavaScript variables must be identified with unique names. These unique names are called identifiers. Identifiers can be short names (like x and y), or more descriptive names (age, sum, totalVolume). The general rules for constructing names for variables (unique identifiers) are: Names can contain letters, digits, underscores, and dollar signs. Names must begin with a letter. Names can also begin with $ and _ (but we will not use it in this tutorial). Names are case sensitive (y and Y are different variables). Reserved words (like JavaScript keywords) cannot be used as names}
https://www.youtube.com/watch?v=chiCqftYf4o
```

**HTML Translation**
```html
<div class="media-container">
  <div class="video-title">Intro to Variables</div>
  <div class="video-container">
     <iframe src="https://www.youtube.com/watch?v=chiCqftYf4o" 
             frameborder="0" 
             allowfullscreen>
     </iframe>
  </div>
  <div class="video-description">
      All JavaScript variables must be identified with unique names. These unique names are called identifiers. Identifiers can be short names (like x and y), or more descriptive names (age, sum, totalVolume). The general rules for constructing names for variables (unique identifiers) are: Names can contain letters, digits, underscores, and dollar signs. Names must begin with a letter. Names can also begin with $ and _ (but we will not use it in this tutorial). Names are case sensitive (y and Y are different variables). Reserved words (like JavaScript keywords) cannot be used as names
  </div>
</div>
```

## 6. SVG
Enables embedding of SVG images. 

**Markdown Grammer**
```
.......triple-backquote....
[svg]
/*rest of the code*/
.......triple-backquote....

```
 
**Example**

``` 
.......triple-backquote....
[svg]
<svg height="100" width="100">
  <circle cx="50" cy="50" r="40" stroke="black" stroke-width="3" fill="red" />
  Sorry, your browser does not support inline SVG.  
</svg>
.......triple-backquote....
```

**HTML Translation**
```html
<div class="code-svg">
  <svg height="100" width="100">
    <circle cx="50" cy="50" r="40" stroke="black" stroke-width="3" fill="red" />
      Sorry, your browser does not support inline SVG.  
  </svg>
</div>
```

comproDLS Markdown is based on GFM (Github Flavored Markdown) and supports all standard elements/markup in GFM. For details, examples and guides refer to https://guides.github.com/features/mastering-markdown/. 

The following sections document the additional markup elements added specifically for comproDLS.
* [Youtube videos](https://github.com/comprodls/marked/wiki/02_comproDLS-Flavored-Markdown#1-youtube-videos)
* [Metadata](https://github.com/comprodls/marked/wiki/02_comproDLS-Flavored-Markdown#2-metadata)
* [Interactive code](https://github.com/comprodls/marked/wiki/02_comproDLS-Flavored-Markdown#3-interactive-code)
* [Mathematical Equations](https://github.com/comprodls/marked/wiki/02_comproDLS-Flavored-Markdown#4-mathematical-equations-mathmllatexascii-math)
* [Cosmatt Widgets](https://github.com/comprodls/marked/wiki/02_comproDLS-Flavored-Markdown#5-cosmatt-widgets)

## 1. Youtube videos
While youtube URL Links can be added via standard GFM link grammar ```[Video Title](http://youtube/link)```, this new markup enables embedding of inline video widgets (in place). The new grammar is a simple extension of GFM *link* markup.

**Markdown Grammar**
```{video-youtube} http://youtube/link```

**Example** 
```{video-youtube} https://www.youtube.com/watch?v=chiCqftYf4o```

**HTML Translation**
```html
<iframe src="https://www.youtube.com/watch?v=chiCqftYf4o" 
        frameborder="0" 
        allowfullscreen>
</iframe>
```

## 2. Metadata
Allows comproDLS metadata tags to be embedded inline. These tags are processed during run time to apply special rules e.g displaying resource specific icons(video icon, html icon) at the top. The new grammar is a simple extension of GFM *quote* markup.

**Markdown Grammar**
```> - [meta] key:value```

Supported keys:values
 - tag-type:video
 - tag-type:text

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

## 4. Mathematical equations (MathML/Latex/Ascii-Math)
Enables embedding of Mathematical equations using MathML, LaTex or AsciiMath mathematical markup languages. 

**Markdown Grammer**
```
.......triple-backquote....
[math]
/*rest of the code*/
.......triple-backquote....

```
 
**Example: MathML**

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

**Example: Ascii-Math**

``` 
.......triple-backquote....
[math]
`x=(-b +- sqrt(b^2 – 4ac))/(2a)`
.......triple-backquote....
```

**Example: Latex**

``` 
.......triple-backquote....
[math]
$$x=\frac{1+y}{1+2z^2}$$

$$\int_0^\infty e^{-x^2} dx=\frac{\sqrt{\pi}}{2}$$
.......triple-backquote....
```


**Javascript Helper**

Plugin - https://www.mathjax.org/

## 5. Cosmatt Widgets
Enables embedding of Cosmatt interactive widgets. 

**Markdown Grammer**
```
.......triple-backquote....
[cosmatt-widget]
/* Input JSON */
.......triple-backquote....

```
 
**Example**
``` 
.......triple-backquote....
[cosmatt-widget]
{
    "type" : "motion-profile",    
    "options" : {
       "data" : {
          "moveDistance": 29,    
          "profileIndex": 1
       } 
    }
}
.......triple-backquote....	
```

**HTML Translation**
```html
<div class="cosmatt-widget" 
   data-cosmatt-widget='{"type" : "motion-profile", "options" : {"data" : {"moveDistance": 29, "profileIndex": 1}}}'>
</div>
```

**Javascript Helper**

Plugin - https://github.com/comprodls/libs-frontend-cosmatt
```javascript
$(".cosmatt-widget").cosmattWidget({
    "type" : "motion-profile"    
    "options" : {
        "data" : {
            "moveDistance": 29,    
            "profileIndex": 1
        } 
    }
});
```

## 6. DLS Embedded Items (Experimental)

Enables embedding of DLS resources (videos, assessments etc.) inside MD. This is experimental and not recommended to be used in production Apps.

**Markdown Grammer**
```
.......triple-backquote....
[dls-embed]
{
    "itemtype" : "my-item-type" // possible values are video, assessment
    "itemcode" : "my-item-code" //DLS Item code of the Video
}
.......triple-backquote....

```
 
**Example**
``` 
.......triple-backquote....
[dls-embed]
{
    "itemtype" : "video" 
    "itemcode" : "Week_1/Understanding_Javascript_video"
}
.......triple-backquote....
	
```

**HTML Translation**
```html
<dls-embed data-item-type="video" data-item-code="Week_1/Understanding_Javascript_video" ></dls-embed>
```

**Javascript Helper**

Plugin - https://github.com/comprodls/libs-frontend-embed
```javascript
//Todo - Get itemcode information/data from product API and init this object
var embeddedItemCodes = {};
$("dls-embed-video").setup({embeddedItemCodes : embeddedItemCodes );
```
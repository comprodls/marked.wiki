comproDLS Markdown is based on GFM (Github Flavored Markdown) and supports all standard elements/markup in GFM. For details, examples and guides refer to https://guides.github.com/features/mastering-markdown/. 

The following sections document the additional markup elements added specifically for comproDLS.
* Youtube videos
* Interactive code 
* Equations (Mathml)



## 1. Youtube videos


**Markdown Grammar**
```{video-youtube}{title} URL```

**Example** 
```{video-youtube}{'Intro to Variables'} https://www.youtube.com/watch?v=chiCqftYf4o```

**HTML Translation**
```
<iframe src="https://www.youtube.com/watch?v=chiCqftYf4o" frameborder="0" allowfullscreen>
</iframe>
```

## 2. Meta Tags

##### Markdown Grammar

```> - [meta] key:value```

**Supported keys:values**
 - tag-type:video
 - tag-type:text

Note: Type defaults to `text` for all other values if key is `tag-type` 

Example: 
```> - [meta] tag-type:video```

##### HTML Output

```
<i class="fa fa-2x fa-play-circle-o"></i>
```

## 3. Interactive Code

##### Markdown Grammar

    ``` language(optional)
    [interactive]
    /*rest of the code*/
    ```
 
Example:

    ``` python
    [interactive]
    var = 100
    if var > 50:
        print "value greater than 50"
        print var
    else:
        print "value less than 50"
        print var
    ```


##### HTML Output

```
<pre code="code-interactive">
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





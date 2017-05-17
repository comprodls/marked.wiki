## 1. New Basepath option

Initialize/Call the `marked` function with `basepath` in options. 

**Usage**:
```
var options = {
    'basepath': URL
}
marked(markdown_content,options)
```

**Usage Example**:
```
marked(markdown_content, {'basePath': 'http://courseware.comprodls.com'})
```

This basepath will be appended/prefixed to all the Relative Image References. For example, the image path in the following image reference will be resolved to "http://courseware.comprodls.com/images/logo.png".


```
![Courseware logo](/images/logo.png) //This is sample grammar inside `markdown_content` string
```


## 2. Open links in new tab

All the external links in markdown grammar/content will open in new window (i.e `target=_blank` attribute is added in HTML translation)

**Example**:

```
[courseware](http://courseware.comprodls.com)
```

**Output**:

```
<a href= "http://courseware.comprodls.com" target="_blank" title="courseware">click to open courseware</a>
```

## 3. Grammar Updates

Note: Please refer [Grammar wiki](https://github.com/comprodls/marked/wiki/02_comproDLS-Flavored-Markdown) for updated grammar rules.
## 1. New Basepath option

Initialize/Call the `marked` function with `basepath` in options.

```
var options = {
    'basepath': URL
}
marked(markdown_content,options)
```

Example:
```
marked(markdown_content, {'basePath': 'http://http://courseware.comprodls.com'})
```

where `markdown_content` is a variable containing markdown string.

## 2. Open links in new tab

Render external links with `target=_blank` attribute. 
(No changes required)

Example:

```
[courseware](http://courseware.comprodls.com)
```

Output:

```
<a href= "http://courseware.comprodls.com" target="_blank" title="courseware">click to open courseware</a>
```

## 3. Grammar Updates

Note: Please refer [Grammar wiki](https://github.com/comprodls/marked/wiki/comproDLS-Grammar-Rules) for updated grammar rules.
# Introduction #

By adding `class="include"` to any anchors in your document, you can now get a simple generic client side include of your content that is accessible when JavaScript is disabled and only sends the minimum html down the wire. All without **you** writing any JavaScript.

# Example #

```
<a class="include" href="/some/page.html">A Normal Link</>
```

This will translate into a HTTP request for `/some/page.html?decorator=body` where the server will only respond with the contents of the Html `<body>` tag

You can also include just a specific div by targeting its ID
```
<a class="include" href="/some/page.html#idofsomediv">A Normal Link</>
```

This would translate into a HTTP request for `/some/page.html?decorator=div&id=idofsomediv`

This also works for multiple divs (with IDs) in the same document

```
<a class="include" href="/some/page.html#idofsomediv,anotherdiv">A Normal Link</>
```

This would translate into a HTTP request for `/some/page.html?decorator=div&id=idofsomediv&id=anotherdiv`

# Installation #

  * You need to have SiteMesh up and running.

  * You need to add the ParameterDecoratorMapper to `/WEB-INF/sitemesh.xml`

```
<mapper class="com.opensymphony.module.sitemesh.mapper.ParameterDecoratorMapper"/>
```

  * You need to create a `body.st` that contains

```
$body$
```

  * You need to add the decorator to `/WEB-INF/decorators.xml`

```
<decorator name="body" page="body.st"/>
```

  * If you wish to include divs you will need to create a `div.st` that contains

```
$query.("id"):{id|$properties.div.(id)$}$
```

  * You need to add the decorator to `/WEB-INF/decorators.xml`

```
<decorator name="div" page="div.st"/>
```

  * Lastly you need to the following JavaScript libraries ( To be merged into a smaller set)

```
<script type="text/javascript" src="/js/jquery-1.3.2.min.js"></script>
<script type="text/javascript" src="/js/core.js"></script>
<script type="text/javascript" src="/js/behaviour.js"></script>
<script type="text/javascript" src="/js/ahah.js"></script>
<script type="text/javascript" src="/js/bindings.js"></script>
```
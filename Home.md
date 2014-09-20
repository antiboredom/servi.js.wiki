# Some Initial Documentation

## Simple Request - Serve any file

```javascript
serveFiles("dirname");
```

Typically you'll create a folder inside the main app folder, "public" or something of that sort which will contain any files that should get served.  Any subdirectories will be accessed via the normal server path conventions:

     server.js
     public
          |
          index.html
          scripts
               |
               javascript.js
          css
               |
               styles.css
          images
               |
               index.png

Then use:
`serveFiles("public");`

URLs would then be:

     http://server_ip:port/index.html
     http://server_ip:port/scripts/p5.js
     http://server_ip:port/css/styles.css
     http://server_ip:port/images/fancy.png

or relative URLs

     /index.html
     /scripts/p5.js
     /css/styles.css
     /images/fancy.png

## Simple Request - Handle Programmatically

```javascript
function run(request) {
    request.respond("Hello World");
}
```

## Simple Request - Define handler - path
	
```javascript
route('/handle',myHandler);
function myHandler(request) {
	// Do something
}
```

## Query String

```javascript
request.params.[name of param]
```

## Form Handling - POST requests

```javascript
request.fields.[name of field]
```

## Database Save Data

```javascript
var names = useDatabase("namesdb");
names.add({name: request.params.name});
```

## Do redirect after 

```javascript
request.redirect("/somewhere");`
```

## Database Get Data
		
```javascript
var names = useDatabase("namesdb");
names.getAll(callback);

function callback(something) {
        namestext = "";
        for (i =0; i < something.length; i++) {
            namestext += something[i].name + " ";
        }
        request.respond("Hi all the peoples and " + namestext );
}
```
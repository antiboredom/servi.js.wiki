# Some Initial Documentation

## Simple Request - Serve any file

```javascript
serveFiles("dirname");
```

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
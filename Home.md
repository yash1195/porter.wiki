

## Documentation for porter-js

porter-js is [Sails.js](http://sailsjs.org/) compatible file uploading module for [Node.js](https://nodejs.org/en/)


porter-js can be easily integrated with any Sails.js (will support other frameworks in the future).

porter's purpose is to upload files to a sails server locally. You can opt to transfer the files to Amazon S3. This transfer will **NOT** be done by the main Node.js server. A different node process will do all the heavy lifting. Meanwhile, the file will always be available for usage.
Just add an asset to porter and the rest will be done  for you.



Currently, it needs [MongoDB](https://www.mongodb.com/). (will support other dbs in future releases)



## Features

- Upload images from user to sails server. ( Saved locally )

- Once an image is added, a token is returned. Only this token is required to fetch back the image.

- Background node process transfers images from local storage to Amazon S3

- Files are deleted from local storage once transferred.

- Image available for usage at all times.


## Installation

Go to your sails project.

Example
```sh
/porter_demo 
```

Install with:

```sh
$ npm install --save porter-js
```

## Usage

Sample HTML form
```sh
<!DOCTYPE html>
<html>
<head>
	...
</head>
<body>
	<form action="/test" method="post" enctype="multipart/form-data">
		<input type="file" name="file1">
		<button type="submit">Upload</button>
	</form>
</body>
</html>
```

### Run the background process which will upload files to the cloud
```sh

Make sure mongodb is running

Go to your sails project

$ cd porter_demo

Go to the porter-js module
$ cd node_modules/porter-js
$ sudo forever start --minUptime 1 --spinSleepTime 1 porter_service.js
```

### To require porter-js

```sh
var porter = require('porter-js');
```

### porter logs

```sh
porter.logs(false);		// Logs can be set to false
				// Logging is enabled by default
```

### Adding a file (Saved only at the server)

```sh
var obj = req.file('file1');

porter
	.addAsset(obj)
	.then(function(token){
		console.log(token); // r159wEJd
						// Porter token for the uploaded file
	}); 
```

_.addAsset returns a bluebird promise which resolves into a token_


_porter uses Skipper to implement streaming file uploads._

### Retrieving the file

```sh

porter
	.getAsset(obj)
	.then(function(data){
		console.log(data);	//  response
	}); 
```

Response will be of the form
```sh
{
  "isResized": false,
  "inCloud": false,
  "token_id": "r159wEJd",
  "url": "/Users/yashchoukse/Documents/codes/web/porter_demo/.tmp/uploads/671fa97c.jpg"
}
```
_.getAsset returns a bluebird promise which resolves into file data_


### Adding a file (Amazon S3 Cloud)

Configuration needs to be set for Amazon S3 bucket
```sh
var bucket = {
	key: 'AMAZON_S3_KEY',
	secret: 'AMAZON_S3_SECRET',
	bucket: 'AMAZON_S3_BUCKET'
}
```
Adding the file

```sh
var obj = req.file('file1');

porter
	.addAsset(obj,bucket)
	.then(function(token){
		console.log(token);	// r159wEJd - Porter token for the uploaded file
	}); 
```

_.addAsset returns a bluebird promise which resolves into a token_


_porter uses Skipper to implement streaming file uploads._

### Retrieving the file

```sh

porter
	.getAsset(obj)
	.then(function(data){
		console.log(data);	//  response
	}); 
```

Response will be of the form
```sh
{
  "isResized": false,
  "inCloud": true,
  "token_id": "S1tN2N1_",
  "url": "https://s3.amazonaws.com/AMAZON_S3_BUCKET/raw_images/b25b4f9c-44c1.jpg"
}
```

## Acknowledgements

A big thank you to ##[Ravi teja](https://github.com/ravitejaobelisk). He mentored and helped me in creating this library.


Furthermore, a big thank you to [Nineleaps Technology Solutions](http://www.nineleaps.com/) for supporting open source development of this module.

Furthermore, thanks to [Steve Francia](https://gihub.com/spf13) for creating Hugo and the [awesome community](https://github.com/spf13/hugo/graphs/contributors) around the hugo project.

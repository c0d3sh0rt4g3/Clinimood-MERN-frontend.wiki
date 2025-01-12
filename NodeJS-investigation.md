## Introduction
I started reading the [nodeJS official documentation](https://nodejs.org/docs/latest/api/) and after an hour or so reading it, I decided to start the [learnyounode step by step tutorial for learning nodeJS](https://github.com/workshopper/learnyounode?tab=readme-ov-file)
## fs
First of all and following the tutorial, I started by learning **fs** method to read files, and handle their info **asynchronously** doing exercises such as:
### Count how many newlines there're in a file
```js
const fs = require('fs');

const filePath = process.argv[2];

fs.readFile(filePath, 'utf8', (err, data) => {
  if (err) {
    console.error(err);
    return;
  }
  const newlines = data.split('\n').length - 1;
  console.log(newlines);
});
```
### Get number of characters inside of a file
```js
fs.readFile(filePath, 'utf8', (err, data) => {
  if (err) {
    console.error(err);
    return;
  }
  console.log(`Number of characters: ${data.length}`);
});
```
### Exporting and importing modules
I created a simple custom module to list files in a directory filtered by extension:
```js
// mymodule.js
const fs = require('fs');
const path = require('path');

module.exports = (dir, ext, callback) => {
  fs.readdir(dir, (err, files) => {
    if (err) return callback(err);
    const filteredFiles = files.filter(file => path.extname(file) === `.${ext}`);
    callback(null, filteredFiles);
  });
};

// main.js
const mymodule = require('./mymodule');

const dir = process.argv[2];
const ext = process.argv[3];

mymodule(dir, ext, (err, files) => {
  if (err) {
    console.error(err);
    return;
  }
  files.forEach(file => console.log(file));
});
```
## HTTP
Then, following the tutorial I got into **http methods** with node as well as using it along with previous knowledge such as **fs** to read files, here's an example:
```js
const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello, World!\n');
});

server.listen(3000, () => {
  console.log('Server running at http://localhost:3000/');
});```
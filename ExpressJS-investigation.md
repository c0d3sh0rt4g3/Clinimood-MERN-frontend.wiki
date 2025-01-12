## Introduction
AS I did with node, I started by reading the [express documentation](https://expressjs.com/) and then, I headed into [the expressworks step by step tutorial](https://github.com/azat-co/expressworks)
## Static
First of all in the tutorial, it's shown how to handle **basic pages** and **paths**, so I did a couple exercises with no major problems

```js
const express = require('express');
const app = express();

// Serve static files from the "public" directory
app.use(express.static('public'));

app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

## GET, POST and DELETE
Then, advancing with the tutorial I learned how to use **GET** and **PUT** methods as well as handling parameters on the query as well as on the **url**, here's an example:

### Handling Query Parameters and URL Parameters
```js
app.get('/user/:id', (req, res) => {
  const userId = req.params.id; // Extracted from the URL
  const queryName = req.query.name; // Extracted from the query string
  res.send(`User ID: ${userId}, Name: ${queryName}`);
});
```

### POST and DELETE Example
Since there wasn't any tutorial about **POST** and **DELETE** methods so I headed to the [Freecodecamp's node and express tutoial](https://www.youtube.com/watch?v=1hpc70_OoAg) whre those methods are explained with examples in an intuitive way, here's an example:

```js
app.post('/user', (req, res) => {
  const newUser = req.body; // Assuming body-parser or express.json() is used
  res.send(`User ${newUser.name} created successfully!`);
});

app.delete('/user/:id', (req, res) => {
  const userId = req.params.id;
  res.send(`User with ID ${userId} deleted successfully!`);
});
```



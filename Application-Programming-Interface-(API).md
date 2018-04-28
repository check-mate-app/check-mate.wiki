# Overview of HTTP methods and what they should do

This example describes a simple blog with posts users can create, read, update and delete.

| Verb          | URI              | Action        | Description              |
|:--------------|:-----------------|:--------------|:-------------------------|
| GET           | `/posts`         | index         | Show all posts           |
| POST          | `/posts`         | create        | Create a new post        |
| GET           | `/posts/:id`     | show          | Show an existing post    |
| PUT           | `/posts/:id`     | update        | Update an existing post  |
| DELETE        | `/posts/:id`     | delete        | Delete a post            |
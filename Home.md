Welcome to the WebAppDevlopment-2019501077 wiki!

# Search:

### Front-end: 

When the user logs into the website, the user will be redirected to the Home page where the user can search for a book either with ISBN number, title of the book or by giving author of the  book. We are using HTML, CSS, Bootstrap for implementing the Search page in our website.

### Server-side:
After logging in and searching for the book he/she required, the user will be displayed with the results. Once the user finds the book that he/she is looking for, the user will be redirected to the book page where the user can get all the details of the book. In the back-end, we will be creating a separate route to the book page using Python, Flask, SQLAlchemy.

### Database Model:

We have stored all the books list in a table which contains ISBN number as a primary key, title of the book and author of the book. We will retrieve the book details by querying the given search by the user.
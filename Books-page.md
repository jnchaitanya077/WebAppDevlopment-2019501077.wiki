# Books Page

### Front-end:
Once the user finds the book that he/she is looking for, the user will be redirected to the book page where the user can get all the details of the book. 
We will be creating a Jinja template for books where we will retrieve an object from the search page that contains ISBN number, title, author of the book, average rating. 
### Server-side:
In the back-end, we will be creating a separate route to the review page to get the reviews of each book. We will implement this entire using Python, Flask, SQLAlchemy.
### Database Model:
We will store all the reviews in the database table that contains username, ISBN, review and rating. Here, we will be taking ISBN as foreign key. We will retrieve the reviews of a book from the review page.
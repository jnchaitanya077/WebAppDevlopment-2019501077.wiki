# Review Page

### Front-end:

When the user wants to add a review to a particular book, the user will click on ‘Add Review’ button then the user will be redirected to the review page. 
We will be creating a Jinja template for reviews where we will retrieve an object from the books page that contains ISBN number, title, author of the book, average rating. 

### Server-side:

Firstly, we will check if the user has given any review earlier for that particular book. If the user doesn’t review the book earlier, he/she will be redirected to the review page to give the review. 
We will write a query in the database to check whether the user has given any review to that particular book. We will implement this entire using Python, Flask, SQLAlchemy.

### Database Model:

We will store the details like ISBN number, title of the book, username in the database.

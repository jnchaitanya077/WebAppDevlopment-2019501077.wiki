# Review Page

### Front-end:

When the user wants to add a review to a particular book, he can add his review in the review section. 
We will be creating a Jinja template for reviews where review page contains ISBN number, title, author of the book, average rating. 

### Server-side:

Firstly, we will check if the user has given any review earlier for that particular book. If the user doesn’t review the book earlier, then he can review the book. If review was given then he will displayed with a message that "You reviewed this book!" and entire review section is hidden. We will write a query in the database to check whether the user has given any review to that particular book. We will implement this entire using Python, Flask, SQLAlchemy.

### Database Model:

We will store the details like ISBN number, title of the book, username in the database.

# Books Page

### Front-end:
Once the user finds the book that he/she is looking for, the user will be redirected to the book page where the user can get all the details of the book. 
We will be creating a Jinja template for books where we will retrieve username and book ISBN from the search page.  
### Server-side:
Before redirecting to the book page, in the back-end, first we will check if the user present in the session. If he is present, we will check that particular user has give review to that book. To check this we will query the database with that book ISBN number with the username. If review is give then reviewing that particular book again is disabled. We will also display all the reviews given to that book. We will implement this entire using Python, Flask, SQLAlchemy.
### Database Model:
Here we will create a table called reviews. In that table we will save username, ISBN, review and rating.
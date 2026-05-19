Book Review API

This is a REST API built using Django REST Framework. It allows users to view books and add reviews. 
It also uses JWT authentication for login and security.

~

Features
	•	User registration
	•	Login with JWT (access + refresh token)
	•	View all books
	•	View single book details
	•	Add reviews to books
	•	View reviews for each book
	•	Edit and delete only your own reviews
	•	Admin can add, update, and delete books

~

Technologies Used
	•	Python
	•	Django
	•	Django REST Framework
	•	SimpleJWT
	•	SQLite

~

How to Run the Project
	1.	Install dependencies:
pip install -r requirements.txt
	2.	Run migrations:
python manage.py makemigrations
python manage.py migrate
	3.	Create admin user:
python manage.py createsuperuser
	4.	Run server:
python manage.py runserver

Then open:
http://127.0.0.1:8000/

Admin panel:
http://127.0.0.1:8000/admin/

~

How to Test the API (Postman)
1.	Register user:
POST /api/register/

2. Login:
POST /api/token/

3.	Copy access token and use:
Authorization → Bearer Token

4.	Books:
GET /api/books/
GET /api/books//
POST /api/books/ (admin only)
PUT /api/books// (admin only)
DELETE /api/books// (admin only)

5.	Reviews:
POST /api/books/<book_id>/reviews/
GET /api/books/<book_id>/reviews/
PUT /api/reviews//
DELETE /api/reviews//

6.	Change password:
POST /api/change-password/

~

Authentication:
This project uses JWT authentication.

~

After login, you get:
	•	access token
	•	refresh token
Use access token in Postman:
Bearer Token

~

Project Structure:
book_review_api/
api/
config/
manage.py
README.md
requirements.txt

~

Notes:
	•	Only admin can manage books
	•	Users can only edit/delete their own reviews
	•	API tested using Postman
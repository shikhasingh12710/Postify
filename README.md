About My Project – Postify

Postify is a Django-based web application that allows users to create, view, update, and delete posts (similar to a mini social media or blogging platform).

The project is built using the Django framework and follows the MVC/MVT architecture, ensuring clean separation between logic, data, and presentation.

🛠️ Technologies Used (Tech Stack)

Backend: Django (Python)

Frontend: HTML, CSS, Bootstrap

Database: SQLite (Django ORM)

Authentication: Django built-in authentication system

Version Control: Git & GitHub

🔁 CRUD Operations in Postify

Postify fully implements CRUD operations:

🔹 Create

Logged-in users can create new posts

Posts can include text content and images

Handled using Django forms and models

🔹 Read

All users can view posts on the homepage

Posts are displayed in reverse chronological order

Users can also search posts

🔹 Update

Users can edit only their own posts

Authorization is enforced using Django decorators and checks

🔹 Delete

Users can delete their own posts

Confirmation is required before deletion

🔐 Authentication & Authorization

User registration and login are implemented

Only authenticated users can create, edit, or delete posts

Unauthorized access is restricted

⚙️ Django ORM Usage

The project uses Django ORM for database operations

No raw SQL queries are used

Models automatically map to database tables

Queries like filtering, ordering, and searching are handled efficiently

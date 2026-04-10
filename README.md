Django CRUD Application

This is a simple CRUD (Create, Read, Update, Delete) web application built using Django. It allows users to manage records with fields like name, contact, address, and email.

🚀 Features
~~~
Add new records

View all records

Update existing records

Delete records

Django admin integration

Form validation using Django ModelForms

Success messages for user actions
~~~
🛠️ Technologies Used
~~~
Python

Django

HTML/CSS (for templates)

SQLite (default Django database)
~~~
📁 Project Structure
~~~
my_site/
│
├── myapp/
│   ├── admin.py
│   ├── forms.py
│   ├── models.py
│   ├── views.py
│   ├── templates/
│   │   ├── index.html
│   │   └── update.html
│
├── my_site/
│   ├── urls.py
│
├── manage.py
~~~
📌 Models

The project uses a single model:
~~~
class Data(models.Model):  
    name = models.CharField(max_length=30)  
    contact = models.CharField(max_length=30)  
    address = models.CharField(max_length=30)  
    mail = models.CharField(max_length=30)  

    class Meta:  
        db_table = "data"
~~~
🧾 Forms

A Django ModelForm is used to handle input:
~~~
class RegisterForm(forms.ModelForm):  
    class Meta:  
        model = Data  
        fields = ['name','contact','address','mail']
~~~

🌐 URLs
~~~
URL	Description

/	Home page (view all + add data)
/addData	Add new record
/updateData/<id>	Update record
/deleteData/<id>	Delete record
/admin/	Django admin panel
~~~

⚙️ Installation & Setup
~~~
Clone the repository

git clone https://github.com/dhanush-1510/Django_CRUD_Application.git

cd your-repo-name

Create virtual environment

python -m venv env

source env/bin/activate   # On Windows: env\Scripts\activate

Install dependencies

pip install django

Run migrations

python manage.py makemigrations

python manage.py migrate

Create superuser (optional)

python manage.py createsuperuser

Run the server

python manage.py runserver

Open in browser:

http://127.0.0.1:8000/

📸 Functionality Overview

Home Page: Displays all records and form to add new data

Add Data: Submits form and saves to database

Update Data: Edit existing record

Delete Data: Remove record from database

Admin Panel: Manage data using Django admin
~~~

🔔 Messages
~~~
The app uses Django messages framework to show:

Record added successfully

Record updated successfully

Record deleted successfully

📌 Notes

Ensure templates (index.html, update.html) are properly created in the templates folder

Database used is SQLite by default

You can customize styling using Bootstrap or CSS

✨ Future Improvements

Add search functionality

Pagination for large datasets

User authentication

REST API integration
~~~
📄 License
~~~
This project is open-source and free to use.
~~~

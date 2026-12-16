# Gym Membership Management

A Django web application for managing gym members and their membership plans.

## Features

- View all registered gym members
- Add a new member
- Edit member details
- Delete members with confirmation
- Select from Basic, Standard, Premium, and VIP membership plans
- Django admin interface for additional member management

## Technology Stack

- Python
- Django
- Django REST Framework
- MySQL
- Bootstrap 5
- HTML and CSS

## Data Model

Each member contains:

| Field | Description |
| --- | --- |
| Name | Member's full name |
| Age | Member's age |
| City | Member's city |
| Membership | Basic, Standard, Premium, or VIP |

Membership options are:

| Plan | Duration |
| --- | --- |
| Basic | 1 month |
| Standard | 3 months |
| Premium | 6 months |
| VIP | 12 months |

## Prerequisites

- Python 3.12 or newer
- MySQL Server
- A database named `gym`
- Pip and virtual environment support

## Installation

1. Clone the repository:

   ```powershell
   git clone https://github.com/VedikaShete21/gym_project.git
   cd gym_project
   ```

2. Create and activate a virtual environment:

   ```powershell
   py -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

3. Install the required packages:

   ```powershell
   pip install django djangorestframework mysqlclient
   ```

4. Create the MySQL database:

   ```sql
   CREATE DATABASE gym;
   ```

5. Open `gym_management/gym_management/settings.py` and update the `DATABASES` values for your MySQL installation if they differ from the defaults:

   ```python
   DATABASES = {
       'default': {
           'ENGINE': 'django.db.backends.mysql',
           'NAME': 'gym',
           'USER': 'root',
           'PASSWORD': 'your_mysql_password',
           'HOST': 'localhost',
           'PORT': '3306',
       }
   }
   ```

   Do not commit real passwords or other credentials to source control.

6. Apply database migrations:

   ```powershell
   cd gym_management
   python manage.py migrate
   ```

7. Create a Django administrator account:

   ```powershell
   python manage.py createsuperuser
   ```

8. Start the development server:

   ```powershell
   python manage.py runserver
   ```

## Usage

- Member directory: http://127.0.0.1:8000/members/
- Django admin: http://127.0.0.1:8000/admin/

Use the member directory to add, view, edit, or delete members. Use the Django admin to manage the same records after signing in with the superuser account.

## Running Tests

From the Django project directory, run:

```powershell
python manage.py test
```

## Project Structure

```text
gym_project/
|-- gym_management/
|   |-- manage.py
|   |-- gym_management/
|   |   |-- settings.py
|   |   |-- urls.py
|   |   `-- wsgi.py
|   `-- members/
|       |-- migrations/
|       |-- templates/members/
|       |-- admin.py
|       |-- forms.py
|       |-- models.py
|       |-- tests.py
|       |-- urls.py
|       `-- views.py
`-- README.md
```

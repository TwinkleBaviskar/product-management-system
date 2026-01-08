


# Product Management System

A Django-based web application with user authentication and role-based access control for managing products.

## 📋 Features

- ✅ **User Authentication**: Secure registration and login system
- ✅ **Role-Based Access Control**: Two user roles (Admin & Regular User)
- ✅ **Admin Capabilities**: Full CRUD operations for products
- ✅ **User Capabilities**: Read-only access to product information
- ✅ **Clean UI**: Responsive Bootstrap interface
- ✅ **Product Management**: Add, edit, delete, and view products
- ✅ **Image Support**: Upload product images
- ✅ **Session Management**: Secure login/logout functionality

## 🏗️ Technology Stack

| Component | Technology |
|-----------|------------|
| Backend | Django 4.0+ |
| Frontend | HTML5, CSS3, JavaScript, Bootstrap 5 |
| Database | SQLite (default) / PostgreSQL |
| Authentication | Django's built-in authentication |
| Templates | Django template language |

## 📁 Project Structure

    product-management-system/
    ├── backend/
    │ ├── core/ # Django project config
    │ ├── accounts/ # Authentication app
    │ ├── products/ # Product management app
    │ ├── templates/ # HTML templates
    │ ├── static/ # CSS, JS files
    │ ├── db.sqlite3 # Database file
    │ ├── manage.py # Django management
    │ └── requirements.txt # Dependencies
    ├── README.md # This file
    └── .gitignore # Git ignore rules



## 🚀 Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Step 1: Clone or Download

    git clone https://github.com/TwinkleBaviskar/product-management-system.git
    cd product-management-system
### Step 2: Create Virtual Environment

    python -m venv venv

### On Windows:
    venv\Scripts\activate

### On macOS/Linux:


    venv/bin/activate

### Step 3: Install Dependencies

    cd backend
    pip install -r requirements.txt

### Step 4: Configure Database

    python manage.py makemigrations
    python manage.py migrate
### Step 5: Create Superuser (Admin)

    python manage.py createsuperuser

### Step 6: Run Development Server

    python manage.py runserver
### Step 7: Access the Application
Homepage: http://localhost:8000

Admin Panel: http://localhost:8000/admin

User Registration: http://localhost:8000/accounts/register/

### 👥 User Roles & Permissions

👑 **Admin User**


* **Full CRUD Access:** Create, Read, Update, Delete products

* **Access Admin Panel:** Django admin interface

* **Manage Users**: View and modify user accounts

 **Features:**

*  "Add New Product" button visible

* Edit/Delete buttons on each product

* Admin badge displayed in navbar

👤 **Regular User**

* **Read-Only Access:** View products only

* **No Modification Rights:** Cannot add, edit, or delete products

**Features:**

* View product list

* View product details

* User badge displayed in navbar

* No modification buttons visible

## 🌐 Application URLs

| URL Pattern | Description | Access |
|-------------|-------------|--------|
| `/` | Homepage (Product list) | All users |
| `/accounts/register/` | User registration | Public |
| `/accounts/login/` | User login | Public |
| `/accounts/logout/` | User logout | Authenticated users |
| `/product/<id>/` | Product details | All users |
| `/product/new/` | Create new product | Admin only |
| `/product/<id>/edit/` | Edit product | Admin only |
| `/product/<id>/delete/` | Delete product | Admin only |
| `/admin/` | Django admin panel | Admin only |


## 📊 Database Models

**User Model**

    class User(AbstractUser):
        is_admin = models.BooleanField(default=False)
**Product Model**

    class Product(models.Model):
        name = models.CharField(max_length=200)
        description = models.TextField()
        price = models.DecimalField(max_digits=10, decimal_places=2)
        image = models.ImageField(upload_to='products/', blank=True, null=True)
        created_at = models.DateTimeField(auto_now_add=True)
        updated_at = models.DateTimeField(auto_now=True)


## 🧪 Testing Credentials

**Default Admin Account**

* Create during setup using createsuperuser command

**Creating Test Users**

1. **Admin User:** Use Django admin or createsuperuser command

2. **Regular User:** Register through the website signup page

## 🛠️ Usage Guide
1. **Registration & Login**
* Navigate to /accounts/register/ to create a new account

* New users are regular users by default

* Login at /accounts/login/ with your credentials

2. **Admin Operations**
* Login as admin

* Click "Add New Product" to create products

* Click "Edit" to modify existing products

* Click "Delete" to remove products

* Use Django admin for advanced user management

3. **User Operations**
* Login as regular user

* Browse product list

* Click "View Details" to see product information

**Developed By,**

**Twinkle Baviskar**



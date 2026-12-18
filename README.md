
# Blood Bank Management System

## Project Overview

The **Blood Bank Management System** is a web-based application developed to manage blood donation activities and blood bank operations efficiently. It helps administrators manage blood donors, blood groups, blood requests, and contact enquiries through a centralized system.

The main objective of this project is to make blood donation management easier and help people find the required blood group when needed.

## Technologies Used

- **Frontend:** HTML, CSS, JavaScript, Bootstrap
- **Backend:** PHP
- **Database:** MySQL
- **Development Environment:** XAMPP
- **Code Editor:** Visual Studio Code

## Features

### User Module
- Home page with blood donation information.
- View About Us details.
- Search for available blood donors by blood group.
- Donate blood by submitting donor details.
- Submit blood requirements.
- Contact the blood bank.

### Admin Module
- Secure admin login.
- Admin dashboard.
- Manage blood donor records.
- View donor details.
- Manage blood groups.
- View and manage blood requests.
- Manage contact enquiries.
- Update About Us page content.
- Update contact information.

## Project Folder Structure

```text
Blood-Bank-Management-System/
│
├── admin/
│   ├── dashboard.php
│   ├── login.php
│   ├── donor_list.php
│   ├── add_donor.php
│   └── ...
│
├── image/
│   └── Project images
│
├── sql/
│   └── blood_bank_database.sql
│
├── about_us.php
├── contact_us.php
├── donate_blood.php
├── home.php
├── need_blood.php
├── search_blood_group.php
├── conn.php
├── footer.php
├── head.php
└── README.md
```

## Installation and Setup

### 1. Install XAMPP

Download and install XAMPP from:

https://www.apachefriends.org/

### 2. Clone the Repository

Open your terminal and execute:

```bash
git clone https://github.com/rutuja-patilkhede/Blood-Bank-Management-System.git
```

### 3. Move the Project

Copy the project folder into the XAMPP `htdocs` directory.

Example:

```text
C:\xampp\htdocs\Blood-Bank-Management-System
```

### 4. Start XAMPP

Open XAMPP Control Panel and start:

- Apache
- MySQL

### 5. Create the Database

1. Open http://localhost/phpmyadmin
2. Create a database named `bbdms`.
3. Select the newly created database.
4. Click the Import tab.
5. Import `sql/blood_bank_database.sql`.

### 6. Configure Database Connection

Open `conn.php` and `admin/conn.php`.

Configure the database connection according to your local MySQL settings.

Example:

```php
<?php
$conn = mysqli_connect("localhost", "root", "", "blood_donation");

if (!$conn) {
    die("Connection error: " . mysqli_connect_error());
}
?>
```

### 7. Run the Project

Open your browser and visit:

```text
http://localhost/bbdms/
```

## Database

The project uses MySQL to store information related to:

- Admin users
- Blood donors
- Blood groups
- Blood requests
- Contact information
- Website page details

## Future Enhancements

- Email and SMS notifications.
- Online donor registration.
- Advanced blood availability tracking.
- Improved user interface.
- Blood donation camp management.

## Author

**Rutuja Patilkhede**

GitHub: https://github.com/rutuja-patilkhede

## License

This project is developed for educational purposes.



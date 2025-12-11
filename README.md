<div align="center">

# 🚗 ParkEasee - Parking Allocation System

### _Simplify Your Parking Experience with Efficient Management Solutions_

[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://html.spec.whatwg.org/)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://www.w3.org/Style/CSS/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

**Park With Us – Life's Easier** 🌟

[Features](#-features) • [Quick Start](#-quick-start) • [Usage](#-usage) • [Contributing](#-contributing) • [Support](#-support)

</div>

---

## 📋 Table of Contents

- [Features](#-features)
- [Quick Start](#-quick-start)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Database Configuration](#-database-configuration)
- [Contributing](#-contributing)
- [Support](#-support)
- [License](#-license)

---

## ✨ Features

- 🚘 **Vehicle Entry Management** - Seamlessly register and track vehicle entries with real-time timestamps
- 💰 **Automated Amount Calculation** - Smart billing system that calculates parking fees based on duration
- 📊 **Parking Capacity Monitoring** - Real-time tracking of available parking slots and occupancy rates
- 🔍 **Vehicle Information Lookup** - Quickly search and view detailed vehicle parking history
- 📅 **Daily Parking Reports** - Comprehensive daily parking activity reports for better insights
- 👤 **User Authentication** - Secure login and registration system for authorized access
- 🎨 **Modern UI/UX** - Intuitive and responsive interface for seamless user experience
- 🔄 **Duplicate Entry Prevention** - Automatic detection and prevention of duplicate vehicle registrations

---

## 🚀 Quick Start

### Prerequisites

Before you begin, ensure you have the following installed:

- **PHP** (version 7.0 or higher)
- **MySQL** (version 5.7 or higher)
- **Apache/Nginx** web server (XAMPP, WAMP, or LAMP recommended)
- A modern web browser (Chrome, Firefox, Safari, or Edge)

### Installation

Follow these simple steps to get ParkEasee running locally:

1. **Clone the repository**
   ```bash
   git clone https://github.com/vinoth-vk-16/Parking-allocator.git
   cd Parking-allocator
   ```

2. **Set up the database**
   ```sql
   -- Create the database
   CREATE DATABASE park;
   
   -- Create the vehicles table
   USE park;
   CREATE TABLE vehicles (
       id INT AUTO_INCREMENT PRIMARY KEY,
       vehicle_number VARCHAR(50) NOT NULL,
       vehicle_type VARCHAR(50) NOT NULL,
       in_time DATETIME NOT NULL,
       out_time DATETIME,
       amount DECIMAL(10, 2)
   );
   ```

3. **Configure database connection**
   
   Update the database credentials in PHP files (e.g., `input_vehicle.php`, `calculate_amount.php`):
   ```php
   $servername = "localhost";
   $username = "root";      // Your MySQL username
   $password = "";          // Your MySQL password
   $dbname = "park";
   ```

4. **Start your local server**
   ```bash
   # Using XAMPP - Copy files to htdocs folder and start Apache & MySQL
   # Access via: http://localhost/Parking-allocator/
   
   # Or using PHP built-in server
   php -S localhost:8000
   ```

5. **Access the application**
   
   Open your browser and navigate to:
   ```
   http://localhost:8000/home.html
   ```

**Expected Output:** You should see the ParkEasee landing page with the tagline "Simplify Your Parking Experience" 🎉

---

## 💻 Usage

### Registering a Vehicle Entry

```php
// Navigate to the Enter Vehicle Details page
// Fill in the form with:
- Vehicle Number: e.g., "TN37AB1234"
- Vehicle Type: e.g., "Car" or "Bike"

// The system will automatically record the entry time
```

### Calculating Parking Amount

```php
// Navigate to Calculate Amount page
// Enter the vehicle number to retrieve parking duration
// The system calculates the fee based on:
- Entry time vs current time
- Vehicle type rates
```

### Checking Parking Capacity

```php
// Access the Parking Capacity page
// View real-time statistics:
- Total capacity
- Current occupancy
- Available slots
```

### Viewing Vehicle Information

```php
// Use the View Vehicle Info feature
// Search by vehicle number to see:
- Entry time
- Duration
- Status (Active/Exited)
- Amount charged (if applicable)
```

<details>
<summary>📸 <strong>Advanced Features</strong></summary>

### Daily Parking Reports
Access comprehensive reports showing all vehicles parked on the current day, including entry times, vehicle types, and current status.

### User Management
The system includes authentication features:
- Secure login system (`login.php`)
- User registration (`register.php`)
- Session management for authorized access

### Booking System
Pre-booking functionality allows users to reserve parking slots in advance through the booking module.

</details>

---

## 📁 Project Structure

```
Parking-allocator/
├── home.html                    # Landing page
├── index.html                   # Main dashboard
├── login.html / login.php       # Authentication system
├── register.html / register.php # User registration
├── input_vehicle.html / .php    # Vehicle entry form
├── calculate_amount.html / .php # Fee calculation
├── parking_capacity.html / .php # Capacity monitoring
├── view_vehicle_info.php        # Vehicle lookup
├── view_today_parking_info.php  # Daily reports
├── booking.html / .php          # Booking system
├── about.html                   # About page
├── contact.html                 # Contact information
├── styles.css / login.css       # Stylesheets
└── *.jpg                        # Image assets
```

---

## 🗄️ Database Configuration

<details>
<summary>Click to view complete database schema</summary>

### Database: `park`

**Table: `vehicles`**

| Column         | Type           | Description                    |
|---------------|----------------|--------------------------------|
| id            | INT (PK, AI)   | Unique vehicle entry ID        |
| vehicle_number| VARCHAR(50)    | Vehicle registration number    |
| vehicle_type  | VARCHAR(50)    | Type of vehicle (Car/Bike)     |
| in_time       | DATETIME       | Entry timestamp                |
| out_time      | DATETIME       | Exit timestamp (nullable)      |
| amount        | DECIMAL(10,2)  | Parking fee (nullable)         |

**Additional Tables** (as per your implementation):
- `users` - For authentication
- `bookings` - For pre-booking management

</details>

---

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit your changes**
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open a Pull Request**

### Contribution Guidelines

- Write clear, descriptive commit messages
- Follow existing code style and conventions
- Test your changes thoroughly before submitting
- Update documentation as needed
- Add comments for complex logic

---

## 💬 Support

Need help? We're here for you!

- 📧 **Email**: Create an issue in the repository
- 🐛 **Bug Reports**: [Open an issue](https://github.com/vinoth-vk-16/Parking-allocator/issues)
- 💡 **Feature Requests**: [Suggest a feature](https://github.com/vinoth-vk-16/Parking-allocator/issues/new)
- 📖 **Documentation**: Check this README and code comments

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

### ⭐ Star this repository if you find it useful!

**Made with ❤️ by the ParkEasee Team**

[⬆ Back to Top](#-parkeasee---parking-allocation-system)

</div>

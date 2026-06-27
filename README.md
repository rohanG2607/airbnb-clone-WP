<div align="center">
  <img src="screenshots/banner.png" alt="Airbnb Clone Banner" width="100%" />

  # 🏡 Airbnb Clone

  **A fully responsive, dynamic vacation rental platform built with WordPress and Elementor.**

  [![WordPress](https://img.shields.io/badge/WordPress-%23117AC9.svg?style=flat-square&logo=WordPress&logoColor=white)](#)
  [![PHP](https://img.shields.io/badge/PHP-%23777BB4.svg?style=flat-square&logo=php&logoColor=white)](#)
  [![HTML5](https://img.shields.io/badge/HTML5-%23E34F26.svg?style=flat-square&logo=html5&logoColor=white)](#)
  [![CSS3](https://img.shields.io/badge/CSS3-%231572B6.svg?style=flat-square&logo=css3&logoColor=white)](#)
  [![JavaScript](https://img.shields.io/badge/JavaScript-%23323330.svg?style=flat-square&logo=javascript&logoColor=%23F7DF1E)](#)
</div>

---

## 📖 Project Overview

The **Airbnb Clone** is a robust, WordPress-based web application engineered to replicate the core aesthetics and functional mechanics of Airbnb. Designed as an academic evaluation project, it demonstrates proficiency in modern web development, Content Management Systems (CMS), and dynamic content rendering. 

By leveraging Custom Post Types (CPT) and Advanced Custom Fields (ACF), the platform seamlessly manages property listings dynamically directly from the WordPress administrative dashboard, proving a solid understanding of data structure and user interface design.

---

## ✨ Features

- **Responsive Design**: Flawless display across mobile, tablet, and desktop devices.
- **Dynamic Property Management**: Add, edit, and manage property listings dynamically via the WP Dashboard.
- **Custom Property Post Type**: Tailored backend architecture for isolating properties from standard blog posts.
- **Property Search UI**: Intuitive and modern search interface.
- **Hero Section & Featured Properties**: High-converting landing page layouts.
- **Individual Property Pages**: Detailed, standalone pages for every property listing.
- **Informational Sections**: "Why Choose Us", "How It Works", and "About".
- **Contact Integration**: Fully functional contact form for user inquiries.

---

## 🛠 Technology Stack

This project was developed utilizing the following technologies and plugins:

- **Core**: WordPress, PHP, HTML5, CSS3, JavaScript
- **Theme**: Hello Elementor Theme
- **Page Builder**: Elementor Pro / Free
- **Data Architecture**: Custom Post Type UI (CPT UI), Advanced Custom Fields (ACF)
- **Addons**: Essential Addons for Elementor
- **Forms**: Contact Form 7

---

## 📸 Screenshots

| Home Page | Property Search |
| :---: | :---: |
| <img src="screenshots/home.png" width="400" alt="Home Page Screenshot"> | <img src="screenshots/search.png" width="400" alt="Search Page Screenshot"> |

| Property Details | Mobile Responsive |
| :---: | :---: |
| <img src="screenshots/details.png" width="400" alt="Property Details"> | <img src="screenshots/mobile.png" width="200" alt="Mobile View"> |

*(Note: Replace placeholder images in the `screenshots/` directory for live previews)*

---

## 🚀 Installation Guide

Follow these steps to deploy and evaluate the project on your local machine using a standard AMP stack (e.g., XAMPP, MAMP, LocalWP).

1. **Clone repository**
   ```bash
   git clone https://github.com/YourUsername/airbnb-clone.git
   ```

2. **Copy project into htdocs**
   - Move the cloned repository folder into your local server's root directory (e.g., `C:\xampp\htdocs\airbnb-clone`).

3. **Start Apache & MySQL**
   - Open your local server control panel and start both Apache and MySQL services.

4. **Import SQL database**
   - Open `phpMyAdmin` (typically at `http://localhost/phpmyadmin`).
   - Create a new database named `airbnb_clone`.
   - Import the provided SQL dump located at `database/airbnb_clone.sql`.

5. **Create `wp-config.php`**
   - Navigate to the `wordpress/` directory.
   - Duplicate the `wp-config-sample.php` file and rename it to `wp-config.php`.

6. **Configure database credentials**
   - Open `wp-config.php` and update it with your local MySQL credentials:
     ```php
     define( 'DB_NAME', 'airbnb_clone' );
     define( 'DB_USER', 'root' );
     define( 'DB_PASSWORD', '' ); // Usually blank for XAMPP
     ```

7. **Run localhost**
   - Open your web browser and navigate to: `http://localhost/airbnb-clone/wordpress/`

---

## 🔐 Dashboard Credentials

To explore the backend, custom post types, and elementor designs, use the following credentials to access the WordPress Admin Dashboard (`http://localhost/airbnb-clone/wordpress/wp-admin`):

- **Username:** `[Placeholder Username]`
- **Password:** `[Placeholder Password]`

---

## 📁 Folder Structure

```text
airbnb-clone/
│
├── database/
│   └── airbnb_clone.sql         # MySQL database dump
│
├── screenshots/                 # UI screenshots for README
│
├── wordpress/                   # Core Application
│   ├── wp-admin/
│   ├── wp-content/
│   │   ├── plugins/             # ACF, Elementor, CPT UI, etc.
│   │   ├── themes/              # Hello Elementor
│   │   └── uploads/             # Property Images & Media
│   ├── wp-includes/
│   └── wp-config-sample.php
│
├── .gitignore                   # Ignored files configuration
├── LICENSE                      # Project license (MIT)
└── README.md                    # Project documentation
```

---

## 🔮 Future Improvements

While this iteration successfully replicates the frontend presentation and data structure of a rental application, future development phases could implement:

- [ ] **Booking Functionality**: End-to-end booking logic and calendar synchronization.
- [ ] **Payment Gateway**: Integration with Stripe or PayPal for live transactions.
- [ ] **User Authentication**: Host vs Guest login portals and user dashboards.
- [ ] **Reviews & Ratings**: User-generated feedback for individual properties.
- [ ] **Google Maps Integration**: Geolocation mapping for property listings.
- [ ] **Wishlist**: Allow users to save favorite properties.
- [ ] **Admin Analytics**: Real-time traffic, booking, and revenue tracking.

---

## 🧠 Learning Outcomes

Building this platform served as a practical application of complex web concepts, yielding several key technical takeaways:

- **Data Modeling:** Gained hands-on experience structuring relational data in a CMS using Custom Post Types and meta fields (ACF).
- **Component-Driven UI:** Mastered responsive design and global styling implementation through Elementor.
- **Environment Configuration:** Deepened understanding of server environments, database migrations, and repository sanitization.
- **Security & Version Control:** Successfully structured a complex web application for Git tracking while isolating sensitive configuration data and local environments.

---

## 👨‍💻 Author

**Rohan Gupta**
- **GitHub:** [github.com/rohan-gupta](https://github.com/your-placeholder)
- **LinkedIn:** [linkedin.com/in/rohan-gupta](https://linkedin.com/in/your-placeholder)
- **Email:** rohan.gupta@example.com

<br>

<div align="center">
  <sub>Built with ❤️ for academic excellence.</sub>
</div>

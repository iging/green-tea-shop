# Green Tea Shop

## Overview

An e-commerce platform for a green tea shop built with PHP and MySQL. It offers user authentication, product management, and order processing. The admin panel simplifies managing products, orders, and user accounts, while customers can browse, add to cart, and complete purchases.

## Features

### User Features

- User registration and authentication
- Browse and search products
- Add/remove products to/from cart
- Wishlist functionality
- Secure checkout process
- Order history and tracking
- User profile management

### Admin Features

- Dashboard with key metrics
- Product management (CRUD operations)
- Order management
- User account management
- Message center for customer inquiries
- Sales and inventory tracking

## Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: PHP
- **Database**: MySQL
- **Server**: Apache/Nginx
- **Libraries**: Boxicons, SweetAlert

## Prerequisites

- PHP 8.2 or higher
- MySQL 10.4 or higher
- Web server (Apache/Nginx)
- Composer (for dependency management, if needed)

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/iging/green-tea-shop.git
cd green-tea-shop
```

### 2. Database Setup

1. Create a new MySQL database named `green_tea`
2. Import the database schema from `database/green_tea.sql`
3. Update database credentials in `components/connection.php`

### 3. Configure Web Server

1. Point your web server's document root to the project directory
2. Ensure mod_rewrite is enabled (for clean URLs)
3. Set proper file permissions:
   ```bash
   chmod 755 -R ./
   chmod 777 -R img/
   ```

### 4. Admin Access

Default admin credentials:

- Email: khadalicioso@gmail.com
- Password: [set during installation]

## Usage

1. Access the website through your web browser
2. Register a new account or use existing credentials to log in
3. Browse products, add to cart, and complete checkout
4. For admin access, navigate to `/admin/login.php`

## File Structure

```
green-tea-shop/
├── admin/               # Admin panel files
│   ├── add-product.php  # Add new products
│   ├── dashboard.php    # Admin dashboard
│   └── ...
├── components/          # Reusable components
│   ├── admin-header.php # Admin header
│   └── connection.php   # Database connection
├── database/            # Database schema
├── img/                 # Product and site images
└── ...
```

## Security

- Password hashing with SHA-1
- Session-based authentication
- Prepared statements to prevent SQL injection
- Input validation and sanitization
- CSRF protection (recommended to implement)

## Contributing

1. Fork the repository
2. Create a new branch for your feature
3. Commit your changes
4. Push to the branch
5. Create a new Pull Request

## License

This project is licensed under the terms of the [MIT License](LICENSE).

## Support

For support or questions, please open an issue in the GitHub repository.

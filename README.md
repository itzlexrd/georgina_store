# اكسسوارات جورجينا - Complete E-commerce Platform

## Project Overview

اكسسوارات جورجينا is a complete PHP and MySQL e-commerce platform designed for selling accessories, sunglasses, watches, jewelry, bags, and belts. The platform features a modern, responsive design with comprehensive functionality for both customers and administrators.

## Features

### Customer Features
- **Product Browsing**: Browse products by categories with filtering and sorting
- **Product Search**: Advanced search functionality with suggestions
- **Product Details**: Detailed product pages with image galleries and reviews
- **Shopping Cart**: Add, update, and remove items from cart
- **Checkout Process**: Secure checkout with multiple payment options
- **User Accounts**: Registration, login, and profile management
- **Order Tracking**: View order history and track order status
- **Product Reviews**: Rate and review purchased products
- **Responsive Design**: Mobile-friendly interface

### Admin Features
- **Dashboard**: Comprehensive admin dashboard with statistics and charts
- **Product Management**: Add, edit, delete, and manage product inventory
- **Order Management**: Process orders and update order status
- **User Management**: Manage customer accounts and admin users
- **Category Management**: Organize products into categories
- **Settings Management**: Configure store settings and preferences
- **Bulk Operations**: Perform bulk actions on products and orders

### Technical Features
- **Security**: CSRF protection, password hashing, input sanitization
- **Performance**: Optimized database queries and caching
- **SEO Friendly**: Clean URLs and meta tags
- **Email Integration**: PHPMailer support for notifications
- **Payment Methods**: Cash on Delivery and Bank Transfer
- **Image Upload**: Secure image upload with validation
- **Session Management**: Secure user session handling

## Technology Stack

- **Backend**: PHP 8.1+ (procedural and OOP)
- **Database**: MySQL 5.7+
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Framework**: Bootstrap 5.3
- **Libraries**: 
  - jQuery 3.6+
  - SweetAlert2 (notifications)
  - FontAwesome (icons)
  - Chart.js (admin charts)
- **Email**: PHPMailer
- **Environment**: XAMPP compatible

## System Requirements

- PHP 8.1 or higher
- MySQL 5.7 or higher
- Apache/Nginx web server
- 512MB RAM minimum
- 100MB disk space
- GD extension for image processing
- OpenSSL extension for security



## Installation Instructions

### Step 1: Download and Extract
1. Download the project files
2. Extract to your XAMPP `htdocs` directory
3. Rename the folder to `accessories_store`

### Step 2: Database Setup
1. Start XAMPP and ensure MySQL is running
2. Open phpMyAdmin (http://localhost/phpmyadmin)
3. Create a new database named `accessories_store`
4. Import the `database.sql` file into the database
5. Run the sample data script: `php sample_data.php`

### Step 3: Configuration
1. Update database credentials in `config/database.php`
2. Set appropriate file permissions for uploads directory
3. Configure email settings from the admin settings page (or update defaults in the code if needed)

### Step 4: Access the Application
- **Frontend**: http://localhost/accessories_store/
- **Admin Panel**: http://localhost/accessories_store/admin/

### Default Login Credentials
- **Admin**: admin@accessoriesstore.com / admin123
- **Customer**: john@example.com / customer123

## Project Structure

```
accessories_store/
├── index.php                 # Homepage
├── database.sql              # Database schema
├── sample_data.php           # Sample data insertion
├── README.md                 # Documentation
├── includes/                 # Core includes
│   ├── db.php               # Database connection
│   ├── auth.php             # Authentication functions
│   ├── functions.php        # Utility functions
│   ├── header.php           # Header template
│   ├── footer.php           # Footer template
│   └── logout.php           # Logout script
├── assets/                   # Frontend assets
│   ├── css/
│   │   └── style.css        # Custom styles
│   ├── js/
│   │   └── main.js          # Main JavaScript
│   └── images/              # Site images
├── pages/                    # Main pages
│   ├── shop.php             # Product listing
│   ├── product.php          # Product details
│   ├── cart.php             # Shopping cart
│   ├── checkout.php         # Checkout process
│   ├── thank_you.php        # Order confirmation
│   ├── login.php            # User login
│   ├── register.php         # User registration
│   ├── profile.php          # User profile
│   └── search.php           # Search results
├── admin/                    # Admin panel
│   ├── dashboard.php        # Admin dashboard
│   ├── products/            # Product management
│   │   └── index.php        # Products listing
│   ├── orders/              # Order management
│   │   └── index.php        # Orders listing
│   └── users/               # User management
│       └── index.php        # Users listing
├── ajax/                     # AJAX handlers
│   └── cart.php             # Cart operations
└── uploads/                  # File uploads
    └── products/            # Product images
```

## Database Schema

### Core Tables
- **users**: User accounts and profiles
- **categories**: Product categories
- **products**: Product catalog
- **orders**: Customer orders
- **order_items**: Order line items
- **cart_items**: Shopping cart items
- **reviews**: Product reviews and ratings
- **settings**: System configuration

### Key Relationships
- Products belong to categories
- Orders contain multiple order items
- Users can have multiple orders
- Products can have multiple reviews
- Cart items are linked to users/sessions

## Configuration Options

### Database Configuration
Update database credentials in `config/database.php`.

### System Settings
Configure these through the admin panel or database:
- Currency and pricing
- Shipping costs and thresholds
- Tax rates
- Contact information
- Social media links
- Payment methods


## Usage Guide

### For Customers

#### Browsing Products
1. Visit the homepage to see featured products
2. Use the navigation menu to browse by category
3. Use the search bar to find specific products
4. Apply filters and sorting on the shop page

#### Making a Purchase
1. Click on a product to view details
2. Select quantity and click "Add to Cart"
3. Review items in the shopping cart
4. Proceed to checkout and fill in details
5. Choose payment method and place order
6. Receive order confirmation

#### Account Management
1. Register for a new account or login
2. View and edit profile information
3. Check order history and status
4. Leave reviews for purchased products

### For Administrators

#### Accessing Admin Panel
1. Login with admin credentials
2. Navigate to `/admin/` directory
3. Use the dashboard for overview

#### Managing Products
1. Go to Products section
2. Add new products with images and details
3. Edit existing products and inventory
4. Use bulk actions for multiple products
5. Organize products into categories

#### Processing Orders
1. Monitor new orders on dashboard
2. Update order status as needed
3. View detailed order information
4. Print order details for fulfillment

#### Managing Users
1. View all registered users
2. Change user roles (customer/admin)
3. Activate/deactivate user accounts
4. Export user data if needed

## Security Features

### Data Protection
- **Password Hashing**: All passwords are hashed using PHP's password_hash()
- **CSRF Protection**: All forms include CSRF tokens
- **Input Sanitization**: All user inputs are sanitized and validated
- **SQL Injection Prevention**: Prepared statements for all database queries
- **XSS Protection**: Output escaping and content filtering

### File Upload Security
- **File Type Validation**: Only allowed image formats (JPG, PNG)
- **File Size Limits**: Maximum 2MB per image
- **Secure Upload Directory**: Files stored outside web root when possible
- **Filename Sanitization**: Uploaded files are renamed securely

### Session Security
- **Secure Session Configuration**: HTTPOnly and Secure flags
- **Session Regeneration**: ID regeneration on login
- **Timeout Handling**: Automatic session expiration
- **Role-based Access**: Admin functions require admin role

## Customization Guide

### Styling and Themes
1. Edit `assets/css/style.css` for custom styles
2. Modify color scheme in CSS variables
3. Update Bootstrap theme if needed
4. Replace logo and images in assets folder

### Adding New Features
1. Create new PHP files in appropriate directories
2. Add database tables if needed
3. Update navigation menus
4. Include necessary JavaScript/CSS

### Payment Integration
1. Extend payment methods in checkout
2. Add payment gateway APIs
3. Update order processing logic
4. Test payment flows thoroughly

### Email Templates
1. Create email templates in includes/
2. Configure SMTP settings from the admin settings page
3. Update email sending functions
4. Test email delivery

## Troubleshooting

### Common Issues

#### Database Connection Errors
- Check MySQL service is running
- Verify database credentials in `config/database.php`
- Ensure database exists and is accessible
- Check PHP MySQL extension is enabled

#### File Upload Issues
- Verify uploads directory permissions (755 or 777)
- Check PHP upload_max_filesize setting
- Ensure GD extension is enabled
- Verify file path configurations

#### Session Problems
- Check PHP session configuration
- Verify session directory permissions
- Clear browser cookies and cache
- Check session timeout settings

#### Performance Issues
- Enable PHP OPcache if available
- Optimize database queries
- Compress images and assets
- Use CDN for static files

### Debug Mode
Debug mode is detected automatically on local environments.

This will show detailed error messages and query logs.

## Maintenance

### Regular Tasks
- **Backup Database**: Regular MySQL backups
- **Update Dependencies**: Keep PHP and libraries updated
- **Monitor Logs**: Check error logs regularly
- **Security Updates**: Apply security patches promptly

### Performance Optimization
- **Database Indexing**: Add indexes for frequently queried columns
- **Image Optimization**: Compress product images
- **Caching**: Implement caching for frequently accessed data
- **CDN**: Use content delivery network for assets

### Monitoring
- **Error Logging**: Monitor PHP error logs
- **Database Performance**: Check slow query logs
- **Disk Space**: Monitor uploads directory size
- **Security**: Regular security audits

## Support and Documentation

### Getting Help
- Check this README for common solutions
- Review code comments for implementation details
- Test with sample data before production use
- Backup before making changes

### Best Practices
- Always test changes in development environment
- Keep regular backups of database and files
- Use version control for code changes
- Document any customizations made

### Contributing
- Follow existing code style and structure
- Add comments for complex functionality
- Test thoroughly before deployment
- Update documentation for new features

---

**اكسسوارات جورجينا** - A complete e-commerce solution built with PHP and MySQL.

For technical support or questions, please refer to the code documentation and comments within the files.

#   g e o r g i n a _ s t o r e  
 
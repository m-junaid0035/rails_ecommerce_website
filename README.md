# Rails E-Commerce Website

A full-stack e-commerce web application built with **Ruby on Rails 8** and **Tailwind CSS**. This project features separate customer and admin panels, comprehensive product management, shopping cart functionality, order processing with Stripe payment integration, and admin controls for inventory and order management.

## Features

### Customer Features
- **Product Browsing**: Browse products by category with responsive grid layout
- **Product Details**: View detailed product information, images, and available sizes/stocks
- **Shopping Cart**: Add/remove products, manage quantities, persist cart state
- **Checkout**: Secure payment processing using Stripe integration
- **Order Management**: View order history and track purchases
- **Responsive Design**: Mobile-friendly interface built with Tailwind CSS

### Admin Features
- **Product Management**: Create, edit, and delete products with image uploads
- **Inventory Management**: Manage product sizes and stock levels
- **Category Management**: Create and organize product categories
- **Order Management**: View and manage customer orders
- **Admin Authentication**: Secure admin panel with Devise authentication
- **Role-Based Access Control**: Admin and user role management

## Tech Stack

- **Framework**: Ruby on Rails 8.0.2
- **Ruby Version**: 3.2.3
- **Database**: SQLite3
- **Frontend**: Tailwind CSS, Stimulus.js, Hotwire Turbo
- **Image Processing**: Active Storage with image variants
- **Authentication**: Devise
- **Payment Processing**: Stripe
- **Asset Pipeline**: Propshaft
- **Web Server**: Puma
- **Pagination**: Pagy
- **Icons**: Font Awesome
- **Deployment**: Docker support with Kamal

## Prerequisites

- Ruby 3.2.3
- Rails 8.0.2
- SQLite3
- Node.js (for JavaScript compilation)
- Bundler

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/m-junaid0035/rails_ecommerce_website.git
   cd rails_ecommerce_website
   ```

2. **Install dependencies**
   ```bash
   bundle install
   ```

3. **Set up the database**
   ```bash
   rails db:create
   rails db:migrate
   rails db:seed
   ```

4. **Install JavaScript dependencies**
   ```bash
   bundle exec rails javascript:install:importmap
   ```

5. **Set up Tailwind CSS**
   ```bash
   bundle exec rails tailwindcss:install
   ```

## Configuration

### Environment Variables
Create a `.env` file in the root directory (if needed for local development):
```
RAILS_MASTER_KEY=your_master_key
STRIPE_PUBLIC_KEY=your_stripe_public_key
STRIPE_SECRET_KEY=your_stripe_secret_key
```

### Database Configuration
The application uses SQLite3 by default. Configuration is in `config/database.yml`.

### Stripe Integration
1. Create a Stripe account at [stripe.com](https://stripe.com)
2. Add your Stripe keys to Rails credentials:
   ```bash
   rails credentials:edit
   ```

## Running the Application

### Development
```bash
./bin/dev
```
This command runs both the Rails server and Tailwind CSS watcher.

Alternatively, in separate terminals:
```bash
rails server
bin/rails tailwindcss:watch
```

The application will be available at `http://localhost:3000`

### Production
Build and run the Docker container:
```bash
docker build -t ecomm .
docker run -d -p 80:80 -e RAILS_MASTER_KEY=<your_key> --name ecomm ecomm
```

## Database Schema

### Models
- **Product**: Product information with attached images and association to categories and stocks
- **Category**: Product categories for organization
- **Stock**: Inventory management (size and quantity tracking)
- **Order**: Customer orders
- **OrderProduct**: Join table for products in orders
- **Admin**: Admin user accounts with role-based access

## Project Structure

```
app/
├── controllers/       # Request handlers
│   ├── admin/        # Admin-specific controllers
│   └── admins/       # Admin authentication
├── models/           # Database models
├── views/            # HTML/ERB templates
├── javascript/       # Stimulus controllers
├── assets/           # CSS and images
└── jobs/            # Background jobs

config/
├── routes.rb         # URL routing
├── database.yml      # Database configuration
└── environments/     # Environment-specific configs

db/
├── schema.rb         # Database schema
├── migrate/          # Database migrations
└── seeds.rb          # Seed data

test/                 # Test files
```

## Key Routes

### Public Routes
- `GET /` - Home page
- `GET /shop` - Shop page with products
- `GET /about` - About page
- `GET /contact` - Contact page
- `GET /categories/:id` - View category products
- `GET /products/:id` - View product details
- `GET /cart` - Shopping cart
- `POST /checkout` - Create order/process payment
- `GET /success` - Order success page
- `GET /cancel` - Payment cancelled page

### Admin Routes (nested under `/admin`)
- `/admin` - Admin dashboard
- `/admin/products` - Manage products
- `/admin/products/:id/stocks` - Manage stock for product
- `/admin/categories` - Manage categories
- `/admin/orders` - View orders
- `/admins/sign_up` - Admin registration
- `/admins/sign_in` - Admin login

## Development

### Running Tests
```bash
rails test
bin/rails test:system
```

### Code Quality
Run Rubocop for style checking:
```bash
rubocop
```

Run Brakeman for security checks:
```bash
brakeman
```

### Database Migrations
Create a new migration:
```bash
rails generate migration MigrationName
rails db:migrate
```

### Assets
Compile assets manually:
```bash
bundle exec rails assets:precompile
```

## Deployment

### Using Kamal (Recommended)
```bash
kamal deploy
```

### Using Docker
See the Dockerfile for production setup. The application is containerized and ready for deployment.

## Security Features

- **CSRF Protection**: Built-in Rails CSRF tokens
- **SQL Injection Prevention**: Using Rails ORM and parameterized queries
- **Secure Authentication**: Devise gem for secure user authentication
- **Password Security**: Encrypted password storage with bcrypt
- **Security Headers**: Configured in Rails security middleware
- **Input Validation**: Model validations and sanitization
- **Secure Payment Processing**: PCI-compliant Stripe integration

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Support

For issues and questions, please create an issue on the GitHub repository.

## Acknowledgments

- Built as a course project for EAD (Enterprise Application Development)
- Uses Rails 8.0 latest features and best practices
- Stripe for payment processing
- Tailwind CSS for styling
- Font Awesome for icons

---

**Repository**: [github.com/m-junaid0035/rails_ecommerce_website](https://github.com/m-junaid0035/rails_ecommerce_website)

**Current Branch**: final-touches

### General Deployment

1. Pull the changes from git
1. Run `composer deploy-prod`
1. If the database has been reset, or this is a fresh deployment, run `php artisan passport:install`

### First-Time Deployment
1. On first deployment, run `composer install --no-dev --optimize-autoloader` before running `composer deploy-prod`
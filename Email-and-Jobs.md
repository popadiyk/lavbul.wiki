1. In .env  add the raw: APP_BASE_URL="http://your base url" 
2. In .env  edit the raw to : QUEUE_DRIVER=database
3. service for mail testing is https://mailtrap.io
4. Run php artisan queue:work 
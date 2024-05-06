1. If there are issues with MySQL not being able to authenticate with the Migration Database when you change the mysql credentials after the first run, you need to remove the old MySQL folder from:  
```linguacafe-docker/docker/mysql```.  
Removing this will create a new database with the updated database credentials and carry out the migration process. 

***

2. If you face the error **Warning: require(/var/www/html/vendor/autoload.php): Failed to open stream: No such file or directory**:  
   ```rm -rf vendor composer.lock && composer install```
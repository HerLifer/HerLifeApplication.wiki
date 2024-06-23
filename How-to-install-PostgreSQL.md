# Window
# Ubuntu
## Step 1: Update the Package List:
First, update your package list to ensure you have the latest information about available packages:
```
sudo apt update
```
## Step 2: Install PostgreSQL:
Install PostgreSQL along with the postgresql-contrib package, which provides additional utilities and extensions:
```
sudo apt install postgresql postgresql-contrib
```
## Step 2: Step 3: Start the PostgreSQL Service
After the installation, PostgreSQL should start automatically. You can verify that the service is running with the following command:
```
sudo systemctl status postgresql
```
If it is not running, you start the service with:
```
sudo systemctl start postgresql
```
## Step 4: Enable PostgreSQL to Start on Boot
To ensure PostgreSQL starts automatically when your system boots up, enable the service:
```
sudo systemctl enable postgresql
```
## Step 5: Switch to the PostgreSQL User
PostgreSQL creates a default user named postgres during the installation. Switch to this user to perform administrative tasks:
```
sudo -i -u postgres
```
## Step 6: Access the PostgreSQL Command Line Interface
Open the PostgreSQL prompt:
```
psql
```
You should now see the PostgreSQL prompt, which looks like this:
```
postgres=#
```
## Step 7: Create a New PostgreSQL User (Optional)

If you want to create a new PostgreSQL user with a password, you can do so with the following command:
```
CREATE USER yourusername WITH PASSWORD 'yourpassword';
```
## Step 8: Create a New Database (Optional)
You can create a new database with the following command:

```
CREATE DATABASE yourdatabase;
```
## Step 9: Grant Privileges to the New User (Optional)
Grant all privileges on the new database to the new user:

```
GRANT ALL PRIVILEGES ON DATABASE yourdatabase TO yourusername;
```
## Step 10: Exit the PostgreSQL Prompt
To exit the PostgreSQL prompt, type:

```
\q
```
## Step 11: Exit the PostgreSQL User Shell
To return to your regular user shell, type:
```
exit
```

## Note:
If you get the error:
![image](https://github.com/HerLifer/HerLifeApplication/assets/113270817/215b04bb-0f71-4c38-a101-cbbad9159c5c)
You should follow these steps:
*  Edit the pg_hba.conf file:
```
sudo nano /etc/postgresql/14/main/pg_hba.conf
```
Ensure it has the following lines for localhost connections:
```
host    all             all             127.0.0.1/32            md5
host    all             all             ::1/128                 md5
```
* Restart PostgreSQL:
```
sudo service postgresql restart
```
* Test the connection with psql:
```
psql -h localhost -U postgres -W
```
Enter newpassword when prompted.




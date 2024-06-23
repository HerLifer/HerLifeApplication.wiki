# Window
## Step 1: Download PostgreSQL Installer
1. Go to the official PostgreSQL download page: https://www.postgresql.org/download/windows/
2. Click on the "Download the installer" link. This will redirect you to the EnterpriseDB download page.
3. Choose the version of PostgreSQL you want to install and click the corresponding download link to download the installer.
## Step 2: Run the PostgreSQL Installer
1. Once the download is complete, run the installer.
2. If prompted by User Account Control, click Yes to allow the installer to make changes to your computer.
## Step 3: Follow the Installation Steps
1. Setup Wizard: Click Next on the welcome screen.
2. Installation Directory: Choose the directory where you want PostgreSQL to be installed or accept the default location and click Next.
3. Select Components: Ensure that "PostgreSQL Server" and "pgAdmin 4" are selected. Optionally, you can also select additional components like Stack Builder, which helps you install additional tools and drivers. Click Next.
4. Data Directory: Choose the directory where PostgreSQL data will be stored or accept the default location and click Next.
5. Password: Enter a password for the PostgreSQL superuser (default user postgres). Make sure to remember this password as it will be used to access the database. Click Next.
6. Port: Choose the port number for PostgreSQL (default is 5432) and click Next.
7. Locale: Select the locale for the database cluster or accept the default and click Next.
8. Ready to Install: Review your settings and click Next to start the installation.
## Step 4: Complete the Installation
The installer will now install PostgreSQL and the selected components. This may take a few minutes.
Once the installation is complete, click Finish to exit the setup wizard.
## Step 5: Verify the Installation
1. Open the PostgreSQL command line tool "psql":
* Go to the Start menu.
* Type psql and select SQL Shell (psql) from the search results.
2. When prompted, enter the following details:
* Server: localhost
* Database: postgres
* Port: 5432
* Username: postgres
* Password: Enter the password you set during installation.
3 You should now see the PostgreSQL prompt:
```
postgres=#
```
## Step 6: Using pgAdmin
1. Open pgAdmin:
* Go to the Start menu.
* Type pgAdmin and select pgAdmin 4 from the search results.
2. Set Master Password:
* The first time you open pgAdmin, you will be prompted to set a master password. This password is used to secure pgAdmin's saved server connection details.
3. Add New Server:
* In the pgAdmin interface, right-click on "Servers" in the left sidebar and select Create > Server.
* In the "General" tab, enter a name for the server.
* In the "Connection" tab, enter the following details:
- Host name/address: localhost
- Port: 5432
- Maintenance database: postgres
- Username: postgres
- Password: Enter the password you set during installation.
- Click Save.
You should now see your PostgreSQL server listed in pgAdmin, and you can start managing your databases.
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




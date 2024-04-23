Step-by-step instructions for installing Infirmary Integrated's Electronic Health Record on Debian:

1) Have a fresh installation of [Debian](https://www.debian.org/).
    1) This can be on a computer you physically own...
    2) Or on a virtual machine (e.g. in [Proxmox](https://www.proxmox.com/en/) or [VirtualBox](https://www.virtualbox.org/))
    3) Or on a virtual private server (e.g. through [DigitalOcean](https://try.digitalocean.com/cloud/) or similar services).
2) From a terminal, update existing packages, repositories, and install necessary packages with the following commands:
```
sudo apt update
sudo apt install nginx mariadb-server php-fpm php-mysql
```
3) Setup the database
    1) Run the command `sudo mysql_secure_installation` to proceed with database initialization. The important points to this step are to set a strong 'root' user password for the database, disable remote login access for root, and proceed with recommended settings.
    2) Enter the database engine with root access with the command `sudo mariadb`
    3) Create a database for Infirmary Integrated to use with the command `create database ii_ehr;`
    4) Create a user and password with access to the database using the command `grant all on ii_ehr.* TO 'infirmary'@'localhost' identified by 'example_password';` ... make sure you replace the example_password with your own secure password!
    5) Now we can update our changes with the command `flush privileges;` and then exit the database with the command `exit`

... to do... set up nginx files, clone the repo, and set up nginx->php-fpm and ssl

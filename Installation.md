## Preparation
### Ubuntu 22.04
Set up a VM running Ubuntu 22.04 LTS Jammy. [Download](https://releases.ubuntu.com/jammy/)

### Coin daemon
For Ferritecoin (FEC) compile/download Ferrite Core v3.0.0+ 
[Repository (koh-gt)](https://github.com/koh-gt/ferrite-core) | [Repository (ferritecoin)](https://github.com/ferritecoin/ferrite-core)

### Dependencies
piWallet uses Apache, PHP5 and MySQL. You will also need Git for pulling the piWallet repository.
Unfortunately, PHP5 is EOL, so you will need to add an external repository to install PHP5 on your Ubuntu 22.04.
```bash
sudo add-apt-repository ppa:ondrej/php
```
```bash
sudo apt update
```
Now install PHP5.6 and dependencies.
```bash
sudo apt-get install php5.6-gd php5.6-mysql
```
And PHP itself so that your browser can access the site later.
```bash
sudo apt install php libapache2-mod-php
```
```bash
sudo apt-get install apache2
```
```bash
sudo apt-get install mysql-server
```
### piWallet
Clone the piWallet repository and move the folder
```bash
cd ~
```
```bash
sudo git clone https://github.com/koh-gt/piWallet/
```
```bash
sudo mv piWallet/* /var/www/html/
```
## Setup Configuration
### Setup mySQL database
Login and prepare database `wallet`.
```bash
sudo mysql -u root -p
```
```mysql
create database wallet;
use wallet;
```
Setup database (copy and paste)
```mysql
SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";
CREATE TABLE IF NOT EXISTS `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `date` varchar(300) NOT NULL,
  `ip` varchar(30) NOT NULL,
  `username` varchar(65) NOT NULL,
  `password` varchar(300) NOT NULL,
  `admin` varchar(1) DEFAULT NULL,
  `locked` varchar(1) DEFAULT NULL,
  `supportpin` varchar(6) DEFAULT NULL,
  `secret` varchar(16) DEFAULT NULL,
  `authused` varchar(1) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=2 ;
INSERT INTO `users` (`id`, `date`, `ip`, `username`, `password`, `admin`, `locked`) VALUES
(1, '', 'localhost', 'piWallet', '4cb9c8a8048fd02294477fcb1a41191a', '1', NULL);
```
```mysql
exit
```
### Edit the piWallet config file
```bash
sudo nano /var/www/html/settings.php
```
```php
<?php

$server_url = "https://ferritecoin.com/";  // ENTER WEBSITE URL ALONG WITH A TRAILING SLASH

$db_host = "localhost";
$db_user = "root";
$db_pass = "";
$db_name = "wallet";

$rpc_host = "127.0.0.1";
$rpc_port = "9573";
$rpc_user = "user";
$rpc_pass = "password";

$fullname = "Ferritecoin"; //Website Title (Do Not include 'wallet')
$short = "FEC"; //Coin Short (FEC)
$blockchain_tx_url = "https://ferritecoin.org/tx/"; //Blockchain Explorer
$support = "system@ferritecoin.org"; // Support eMail
$hide_ids = array(1); //Hide account from admin dashboard
$donation_address = "fec1qj5dfpshuaqw4jf2g5mg7ktqxxu9r2me8nnhj0z"; //Donation Address

$reserve = "0"; //This fee acts as a reserve. The users balance will display as the balance in the daemon minus the reserve. We don't reccomend setting this more than the Fee the daemon charges.
//Recaptcha
$public = "Recaptcha_publickey_here";
$secret = "Recaptcha_privatekey_here";


?>
```
## Login
```bash
sudo systemctl start apache2
sudo systemctl enable apache2  // start on startup
sudo nano /etc/apache2/apache2.conf

```
```
username = piWallet
password = changeme
```
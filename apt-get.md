apt-get can be used for the installing and upgrading of packages in Ubuntu. apt-get has a database of available packages. This database needs to be updated in order to be able to install the latest software packages. To update the package database:
```
sudo apt-get update
```
To upgrade all of your currently installed packages you can then run:
```
sudo apt-get upgrade
```
Or to upgrade only a specific package:
```
sudo apt-get upgrade packageName
```
To search for a package
```
apt-cache search keyword
```
To install a new package with apt-get:
```
sudo apt-get install packageName
```
To remove a package with apt-get:
```
sudo apt-get remove packageName
```
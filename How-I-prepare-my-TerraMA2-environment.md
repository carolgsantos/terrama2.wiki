# Welcome to my TerraMA2 wiki! #

Here I will post all my tricks and tips to organize and generate my TerraMA2 development environment.

## Clone Git Repository ##
First of all, we should create our codebase folder and configure our TerraMA2 repository:

```shell
git config --global http.sslVerify "false"
git clone https://github.com/carolgsantos/terrama2.git .
git checkout -b b4.0 origin/b4.0
git remote add upstream https://github.com/TerraMA2/terrama2.git
```
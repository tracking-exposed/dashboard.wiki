# How to prepare the environment to be use the shiny app?

### First, you should install Rbase
```
sudo echo "deb http://cran.rstudio.com/bin/linux/ubuntu xenial/" | sudo tee -a /etc/apt/sources.list
sudo apt-get update
sudo apt install libssl-dev libcurl4-openssl-dev libxml2-dev
sudo apt-get install r-base r-base-dev
```
### Second, you can install Rstudio

Download links can be found here:
https://www.rstudio.com/products/rstudio/download/

### Navigate to the app folder in RStudio
Rstudio automatically detects missing packages and shows dialog windows to install them. Install everyhing, change the dataset path to one of your own. Everything should work.
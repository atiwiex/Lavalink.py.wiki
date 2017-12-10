# Install java
## Apt based distros
Run in terminal `sudo apt-get update` then `sudo apt-get install openjdk-8-jre `
## CentOS and Fedora
Run in terminal `sudo yum install java-1.8.0-openjdk`

# Editing state.py in the local Discord install
Run in terminal `python3.6 -m site` after running that you should see multiple file locations listed, find the one that looks like `/usr/local/lib/python3.6/dist-packages` or `/usr/local/lib/python3.6/site-packages`
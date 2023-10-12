## Installing VSCode, Git, and pyvmomi

This step is pretty straightforward. We need to install these three services.
To install VSCode, we need to run `sudo snap install code --classic`. 

To install pyvmomi, there are several commands that need to be ran. 

First, install Pip with:
```
sudo apt update
sudo apt install python3-pip
```

Next, we can use Pip to install pyvmomi.
```
pip3 install wheel
pip3 install pyvmomi
pip3 install pyvim
```

Once VSCode and pyvmomi are installed, we can go ahead and install Git.
To install Git, we have a few commands we need to run:
```
sudo add-apt-repository ppa:git-core/ppa
sudo apt update
sudo apt install git
```
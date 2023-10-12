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
Once Git is installed, we'll need to configure our global username and email for our GitHub account.
```
git config --global user.name "USERNAME"
git config --global user.email "email@email.com"
```

Now we should be able to pull our Repository from GitHub to VSCode.

### Deliverable 1:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/1a35a4d7-ef9f-4cbf-8cce-36a72647644a)
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/bbe00423-f41a-40e4-92d4-f3e7304c2437)

Now inside VSCode, we can open the terminal and start messing with python code. Here is the simple print that we were instructed to create in the video:
### Deliverable 2:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/7a382699-c3f8-49f6-b132-5d2aaccdb25d)



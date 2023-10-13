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

## My Python Program

For my Python Program, I created a nice little menu that allows you to connect to vCenter, check Connection Info, Session Info, and Search for VM's. 

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/8e35162b-ea4d-4220-aabd-11f5cdead748)


I divided all of these into separate functions, and will break down each one.

### vmConnect()
```
def vmConnect():
   s = ssl.SSLContext(ssl.PROTOCOL_TLSv1_2)
   s.verify_mode = ssl.CERT_NONE


   global si
   passw = getpass.getpass()
   si = SmartConnect(host = "vcenter2.micah.local", user = "micah.adm", pwd = passw, sslContext=s)
   print(colored('\nConnected!', 'green'))
   input(colored('\nPress ENTER to go back to the Main Menu', 'yellow'))
   main_menu()
```
This allows me to connect to my vCenter server. Exact same setup as we did in the previous deliverables.

### connectionInfo():
```
def connectionInfo():
   currentSession = si.content.sessionManager.currentSession
   print ("\nAgent: " + currentSession.userAgent)
   print ("Username: " + currentSession.userName)
   print ("Server: " + si.content.about.name)
   print ("Key: " + currentSession.key)
   input(colored('\nPress ENTER to go back to the Main Menu', 'yellow'))
   main_menu()
```
This will print out all of these built in parameters for vCenter. Such as userAgent and userName. 

### sessionInfo():
```
def sessionInfo():
   aboutInfo=si.content.about
   print(aboutInfo)
   input(colored('\nPress ENTER to go back to the Main Menu', 'yellow'))
   main_menu()
```
This is very similar to connectionInfo, except it prints the content.about of our connection.

### vmSearch() and print_vm_info():
```
def vmSearch():


   search = input("Enter a VM: ")


   container_view = si.content.viewManager.CreateContainerView(
       si.content.rootFolder, [vim.VirtualMachine], True
   )


   vm_list = container_view.view


   if not search:
       for vm in vm_list:
           print_vm_info(vm)
           print("-" * 30)
   else:
       matching_vms = [vm for vm in vm_list if search.lower() in vm.name.lower()]


       if matching_vms:
           print(colored(f"\nMatching VM's with '{search}':", 'yellow'))
           for vm in matching_vms:
               print_vm_info(vm)
               print("-" * 30)
       else:
           print(colored(f"\nNo Matching VM's found for '{search}'. Here is a list of all available VM's.", 'red'))
           time.sleep(1)
           for vm in vm_list:
               print_vm_info(vm)
               print("-" * 30)


def print_vm_info(vm):


   print(colored("VM Name:", 'green'), vm.name)
   print(colored("Power State:", 'green'), vm.runtime.powerState)
   print(colored("Number of CPUs:", 'green'), vm.config.hardware.numCPU)
   memory_in_gb = vm.config.hardware.memoryMB / 1024
   print(colored("Memory (GB):", 'green'), f"{memory_in_gb:.2f}")
   print(colored("IP Address:", 'green'), vm.guest.ipAddress)
   #if vm.guest and vm.guest.ipAddress:
       
       


main_menu()
```

This was the meat and potatoes of this assignment. The initial vm_list setup was very confusing, but I was luckily able to get documentation on that setup. Next, I was able to parse the vm's in my vm_list, and compare them with my matching_vm's from the user input. 

The print_vm_info function was created to make the code look better. It has all of the parameters that need to be printed for the deliverable that can then be ran against the vmSearch function. 

### Main Menu and Exit
This isn't really important at all, but I thought it would be bold to include anyways. It's just a very basic Main Menu setup using a while loop and if statements.
```
def main_menu():
   while True:
       print("\n Main Menu:")
       print("1. Connect to vCenter")
       print("2. Connection info")
       print("3. Session info")
       print("4. Search for VM")
       print("5. Exit")


       selection = input("\nSelect an Option ")


       if selection == '1':
           print("\n")
           vmConnect()
       elif selection == '2':
           print("\n")
           connectionInfo()
       elif selection == '3':
           print("\n")
           sessionInfo()
       elif selection == '4':
           print("\n")
           vmSearch()
       elif selection == '5':
           print(colored('Goodbye!', 'green'))
           exit()
```

### Mute Deprecation
My code was running fine, but I was getting deprecation warnings on the connection. It wasn't a "problem", but it was visually unappealing. Luckily, David gave me this quick fix.
`warnings.filterwarnings("ignore", category=DeprecationWarning)`

10/10, would recommend. 

## Reflection
In conclusion, this wasn't a hard assignment, just very tedious. I know almost nothing about the pyvmomi framework, so there was definitely a huge learning curve. Once I found the necessary information about how pyvmomi works, I was able to get a pretty robust running code. I'm just happy it works!





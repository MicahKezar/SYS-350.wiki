# Step 1: Add Server 19 and VCSA ISOs to DataStore 2
Enable SSH on your ESXi, then SSH into your ESXi from MGMT. 

Use wget to download the Windows Server 2019 and VCSA Server. (http://192.168.7.240/isos OR http://192.168.7.241/isos)

## Deliverable 1:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/6c571126-d0d0-4214-863b-b1537c22ca04)

# Step 2: Setting up AD01

* In vCenter, allocate 2 CPUs and 6-8GB of RAM
* Start the Build on VMNetwork, getting a DHCP IP from Joyce
* ctr+shift+F3 at admin password screen 
* Put sysprep window to side and open Powershell
* Use sconfig to fully update the system until there are no more Recommended updates available. (Run this multiple times.)
* Set Updates to Manual once complete
* Set timezone to Eastern Standard Time

A beautiful script to set up SSH and Sysprep:
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
# a good time to complete via remote ssh
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Write-Host "Create a deployer user: Enter Password"
$pw = Read-Host -AsSecureString
New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true
Add-LocalGroupMember -Group Administrators -Member deployer
Write-Host "Pull down unattend.xml and then sysprep the box"
wget https://raw.githubusercontent.com/gmcyber/480share/master/unattend.xml -Outfile C:\Unattend.xml
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
Write-Host "Set Power to High Performance"
powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```

### Installing ADDS and DNS through PowerShell

`Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools`

`Get-Command -Module ADDSDeployment`

`Install-ADDSForest -DomainName 'micah.local'`

Within the DNS GUI under yourname.local, you can create your A records. When creating A records, you can also check the box creating the associated PTR records.

## Deliverable 2
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/4d7baf2e-dff8-4fcf-a7fc-a4a4ae86a15b)

# Step 3: VSphere installation 
Before we get started, set up DNS records for vCenter & ESXi. 

Now, on MGMT, mount the VCSA ISO to our CD/ROM. Now we can run through the vSphere installer.
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/f3a23e0e-6c25-4187-8dc9-81364e8c976d)

After running through the installer, we can sign into our vCenter management with our administrator account. We need to update our vCenter to make sure it's newer or the same version as our ESXi host. 

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/30c653b0-0609-4e4c-bae8-bd6e18bf0bf4)

Once that's all done, we can go ahead and access our vSphere client. Within the client, we can create a new datacenter called "SYS-350", and add our superX as a host to it. 

Lastly, make sure to add the licenses for both vCenter and superX. Once you add them, you can also assign the licenses in the assets tab.

## Deliverable 3
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/d0caa255-71bf-44ed-90df-c936e61d2e0a)

# Step 4: SSO Integration
In the top left of vSphere, click the 3 lines. Click Administration, and go to Configuration. 

In Configuration, Add a new Identity Source. Use Active Directory (Integrated Windows Auth), and select yourname.local for the domain. Set it as default. 

Go to Users and Groups, Groups, and edit Administrators. Add a new member. Select yourname.local and search for Domain Admins. This will make any domain admin log in as an administrator. We can then log out, and then log in with our adm account and get full access to our vSphere without logging in as the "Administrator" user.


## Deliverable 4
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/7bcaadd5-35ec-408e-8c1e-282baab2640e)

# Reflection
This lab was definitely more tedious than others. One part that was really messing me up was how deep in the rabbit hole we went. Going from vCenter to MGMT, to vSphere, just to bring in our vCenter VM's. I mentally got lost a few times. I need to make a map demonstrating where along the Matrix I am, haha. Besides that, the installation process for everything was very easy. It just happened to be a lot of work. 

The only minor issue I ran into was my super7 host font changed into some super thin gothic font that is barely readable. It made it super hard to navigate the vCenter. 

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/d5d17b38-cc2c-4b67-b64c-f2609a4caf32)
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/148fff80-c936-441a-891f-4cfc16f21fc6)
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/3e8f9ebd-f5ee-42be-b71d-081362f4c50d)

I tried googling it to see if anyone else had similar issues, and the only one I could find was from someone who had Firefox. I'm using Chrome. Their solution didn't work for me, so I'm still rocking this super hard to read font with no real way to change it. Hopefully it resolves on its own. If not, I'm really hoping there's a way to fix it.


# Part 1 - Nested Virtualization

First thing we need to do is create 3 DNS records for nested1, nested2, and nested3. You can do this through PowerShell or the GUI. For simplicity, I'm just going to use the GUI.

To check to see if they were successfully added, we can run `Get-DnsServerResourceRecord -ZoneName yourname.local -RRType A`

This will be our first deliverable.

## Deliverable 1:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/02165210-2c52-4a83-af0c-687128bcfa93)

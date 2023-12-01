<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-c8a8322f-7fff-d0f3-e0f9-6ff7195db81a"><div dir="ltr" style="margin-left:0pt;" align="left">
💡Linked Clones are exceptionally handy when fast deploys are needed and when a good deal of the OS's disk footprint can remain static.  They become less so when massive feature and security updates occur frequently.  We are going to use a relatively painful process to create a linked clone with the goal of automating this with a couple lines of powershell at the end of this milestone.
</div></b><!--EndFragment-->
</body>
</html>

## Parent Disk
Create an ubuntu22.04-base virtual machine and prepare it for cloning.  

* VM Generation: 1
* Network: HyperV-WAN
* At least 2GiB ram

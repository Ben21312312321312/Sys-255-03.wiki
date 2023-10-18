In today's Lab, the focus was to set up a Windows 2019 Server Core machine to act as a file server. by Using the command line to perform usual local tasks (change the IP, change the server name, etc).  
I also had to Connect to the new server FS01 from AD02 using RSAT and add File Services.

The first step of the process was to set up my FS01 so I could run the necessary commands to enable my computer to run a security group as well as my main domain.

I set this up using these steps 
1.   The Local Administrator for this server. Note: be sure to document the user ID and password you create.

2. Set the IP address settings and the Server name using the command line: config.  The following screenshot shows what your network configuration and config status should look like.

I also have to figure out how to map my s drive to my new group Sales

1. Open the Group Policy Management Console
2. In the Group Policy Management Console, Right Click and Select “Create a GPO in this domain, and Link it here”
3. Name the new GPO You can name the new GPO whatever you like, I’ve named mine “Users – Mapped Drives I can later add additional drive mappings to this GPO.
4. 

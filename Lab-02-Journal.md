In this lab today I used the Server Manager to create an active directory. In the lab, I use the Server Manager server roles tool to configure the first active domain which leads to the ability to connect to the domain controller. To create a foundation for those changes I needed to create two new users one with admin abilities and one without as well as changing the machine's desktop name to the domain. Tip:  Anytime you have a new system that needs to join the domain, it needs to refer to the domain’s DNS server.  This concept may trip you up in follow-on assessments if you neglect this …

Tech vocab:
1. Reverse DNS: Add a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network by selecting the New Zone options from the right-click context menu as shown below.  Use the defaults, and add a Network ID for 10.0.5.

2. DNS record: The following commands run from ad01 show that we cannot access fw01 by name and only by IP address.  We are going to create a DNS record on our server such that anyone using ad01 as a DNS server (including itself) can resolve the domain name fw01.yourname.local to 10.0.5.2.

3. DNS: After installation and a lengthy reboot, you will find that your ad01 server's network configuration has changed somewhat.  Your DNS server now points to 127.0.0.1 (which is the local loopback adapter for ad01, i.e. it’s pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server.


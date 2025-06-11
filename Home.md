**CID** (*Closed In Directory*) is a set of bash scripts for inserting and managing Linux computers in <a href="https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview">Active Directory (AD)</a> domains. Modifications made to the system allow Linux to behave like a Windows computer within AD.  

You can do things like:  
- Run logon scripts
- Automatic mounting of network drives (shared folders)
- Automatic configuration of the printers
- Offline logon
- Automatic granting of privileges to users (e.g. access to the `sudo` command)
- GUI and CLI tools for managing the <a href="https://wiki.samba.org/index.php/Main_Page">Samba</a> server (File and Print Server)
- Apply disk quota per shared directory (such as Windows Server)

CID consists of four main tools subdivided into two GUI tools ([cid-gtk](#cid-gtk) and [cid-change-pass-gtk](#ccp_ccp-gtk)) and two CLI utilities ([cid](#cid) and [cid-change-pass](#ccp_ccp-gtk)). Both pairs contain equivalent features and they all accept the following general options as a argument in the command line:  

| Options           | Description      |
| ----------------- | ---------------- |
| **-v, --version** | Show the version |
| **-h, --help**    | Show the help    |


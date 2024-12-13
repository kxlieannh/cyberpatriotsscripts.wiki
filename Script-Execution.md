# How to execute scripts on VM

## GitHub:

Open GitHub and log in

Navigate or Search for our repository ( kxlieannh/cyberpatriotscripts )
￼
Go to your branch (Depending if your on windows or linux)

## Executing on Windows:

  Open Powershell ISE (Open as Administrator)

Navigate to File in the top left corner

Open a New file

Copy the script from GitHub 

Paste Script into Powershell ISE from GitHub

Save script in Powershell ISE with the same name from GitHub  (end with .ps1)

Be sure to save the script to your C: /Documents

Go back to Powershell ISE and navigate to your Documents Directory ( `cd ./Documents` )

Execute your script using ./  for example `./filename `

If you are creating another script repeat the same process. Do not run these scripts on your host, only in VM.


## Executing on Linux: 

Open Terminal 

Install Leafpad using `sudo apt-get install leafpad`

Open Leafpad using command `leafpad `

Copy and paste script into Leafpad from GitHub  

Save file to your Linux Desktop using the same name from GItHub   (end with .sh)

Close leafpad or go to Terminal and use keys cntl+c 

Navigate to your Desktop ( ## cd /Desktop )

Change script into a executable ## chmod +x filename.sh

Execute script using command `bash filename.sh` 

If you are creating another script, repeat the same process. Do not run these scripts on your host, only in VM.

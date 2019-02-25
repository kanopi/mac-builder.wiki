# MacOS Configuration Checklist

## Previously Owned Laptops
1. Boot in recovery mode (cmd+R)
1. Disk manager > Reformat
1. Reinstall MacOS
1. Follow steps below

## First Boot/Admin Configuration
1. Create “Kanopi Admin” as the first user with account name “kanopi”
1. (I always use the dewy leaf icon for us but that isn’t a requirement. ha.)
1. Create secure note in LastPass titled “[Employee Name] Laptop Admin”
1. Add admin password to secure note
1. Turn on Location Services
1. Turn off analytics/error reporting
1. Turn off Siri
1. Skip fingerprint login
1. Skip iCloud login

## User Account Configuration
1. Create a new user account
1. Create “First Last” account with user name “first” all lower case
1. Set user account to Administrator type
1. Set a fun default password
1. Pick a default profile icon - I try to map to their interests when possible
1. Do not enable guest account

## Security Configuration
1. Settings > Security > Turn on FileVault (this can take a while; machine must be plugged in to run)
1. Select “Use Encryption Key”
1. Record key in a secure LastPass note
1. Enable Firewall
1. Go to Advanced settings and enable Stealth Mode
1. Log out after 30 minutes
1. Require password after 1 minute

## Sharing Configuration
1. Replace “Kanopi Admin’s” with the Employee’s first name

## Software
1. App Store will let you run OS updates even without an iCloud login, so make sure that Mojave is installed and the OS is up to date
1. Enable AirDrop for everyone
1. Locally, check out or git pull our latest build script (I will add the desktop image and welcome note to this package)
1. AirDrop repo folder to new machine
1. Comment out or remove things from the install script according to user account type
   1. Developers
   1. Creatives
   1. Admins
1. `chmod +x install.sh` (this installs most all our software via Homebrew)
1. `./install.sh`
1. Babysit the script while it runs to enter passwords at random intervals
1. If installing VirtualBox, you will need to allow the Oracle extension to run from the security settings

## Finishing Touches
1. Log in as the primary (non-Kanopi) user
1. Skip all personalization settings and double-check privacy settings as you go through the first boot config for this user
1. Add browser extensions for the following
   1. LastPass (use the universal installer for all browsers: Chrome, Firefox, Opera, Safari - you will have to actually OPEN the browsers once to do this)
   1. Zoom (I only add this to Chrome)
1. Move desktop image to Pictures folder
1. Set desktop image
1. Import welcome note to Notes app and edit appropriately
1. Pin note to Notes app
1. Include a slip of paper that says welcome, gives them the account password, and prompts the user to look in the Notes app

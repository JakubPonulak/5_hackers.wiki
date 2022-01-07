### What is Deployment?
Deployment is the process in which we take our website content and publish it to the internet. In our case, once deployed, our website can be accessed from our local environment to the internet. In web development, deployment refers to pushing changes or updates from one deployment environment to another. Deployment is a vital part of web development as it helps our website reach larger audiences and connects us to the internet.

### Equipment
* Raspberry Pi: is a small sized computer that plugs into a computer monitor or TV, and uses a standard keyboard and mouse. The raspberry pi uses what is called a system on a chip, which integrates the CPU and GPU in a single integrated circuit, with the RAM, USB ports, and other components soldered onto the board.
* Extra equipment we used: A computer monitor, keyboard, and mouse plugs into the raspberry pi in order to edit the terminal to deploy the website.

### Simplified Deployment Procedure:
1. Keeping track of all equipment: Making sure to have all equipment (Raspberry Pi with monitor, keyboard and mouse).
2. Git setup: Setting up environment to synchronize any changes
3. Flask, Python: Setting up virtual environment (venv) and Pip packages to run  the Web Application on the deployment host. This process involves requirement.txt and resolving any dependencies for Web Application. 
4. Service File: Gunicorn testing and running the Web Server in WSGI standard.
5. Nginx setup: Build a Reverse Proxy configuration setup directing HTTP(S) requests to Web Application.
6. DNS routing and port forwarding: Creating a friendly domain name to route to the server hosting the Web Application proxy. 
7. Certbot (certbot --nginx): This is certificate setup to enable your Web Application to be secure.

### Maintaining Deployed Website: 
1. Planning: Create an aim of when website should be deployed 
2. Development: Work on local/developmental environment
3. Testing: Examine all changes to make sure it is running smoothly
4. Deployment: Launching website onto the internet 
5. Monitoring: Updating live project to keep it up to date

### Deployment Frequency
Our project will be updated after the end of each week or after any major project changes by the deployment manager. **In the case that the deployment manager is unavailable, clear instructions will be provided for the group in order to maintain the running website.** It is important so that we keep a consistent routine in order to keep up the latest version. In order to effectively do this, we need to test to make sure that all changes being implemented are running without problems and are debugged. 

### Release Day Policy
1) Freeze Coding, Make Final Commits Day Before Due Date At 6:00 PM (If extra time is necessary, communicate!)
2) Deploy Website After Coding Finishes By 7:00 PM
3) Update Ticket + Tangibles By 8:00 PM
4) Update ReadMe By 8:00 PM
5) Create Review Ticket by 8:00 PM

### Deployment Update Step By Step
* 1 // update to the latest code without removing the project
* 2 git fetch origin
* 3 // If you want to run clone command instead of updating the project
* 4 // remove existing project so that you can run below clone command
* 5 rm -rf 5 hackers
* 6 // Get the latest project code (project folder name: 5 hackers)
* 7 git clone https://github.com/JakubPonulak/5 hackers
* 8 // Go to your project folder
* 9 cd 5 hackers or cd /home/ubuntu/5 hackers
* 10 // Create your virtual environment called "5 hackers venv"
* 11 // You don't need to do below steps (reboot is needed)
* 12 // if there is no change in the project environment,
* 13 virtualenv p /usr/bin/python3 5 hackers vent
* 14 // Activate your virtual environment
* 15 source 5 hackers venv/bin/activate
* 16 / Install gunicorn
* 17 pip install gunicorn
* 18 // Install all modules based on your project requirments
* 19 pip install
* -r requirements. txt
* 20 // reboot or power down/up the board when you get a new project
* 21 // so that systemd runs the new project again while booting up.
* 22 reboot

### Subdomains and multiple APPs
* Goto freenom.com and register your public IP Address to a Domain!
* Port Forward your public IP address access to your Nginx/RPi server!


### What is Certbot?
Certbot is is a free, open source software tool for automatically (using Let’s Encrypt certificates on manually-administrated websites) enabling HTTPS. Installing Certbot allows our website to be secure (http --> http**s**).

### Certbot Step by Step
* 1 // SSH into the server
* 2 // Install snapd
* 3 // Ensure that your version of snapd is up to date
* 4 $ sudo snap install core; sudo snap refresh core
* 5 // Remove certbot-auto and any Certbot OS packages
* 6 // Install Certbot
* 7 $ sudo snap install --classic certbot
* 8 // Prepare the Certbot command
* 9 $ sudo ln -s /snap/bin/certbot /usr/bin/certbot
* 10 // Get a certificate and have Certbot edit your nginx configuration 
* 11 $ sudo certbot --nginx
* 12 // Test automatic renewal
* 13 $ sudo certbot renew --dry-run
* 14 // The command to renew certbot is installed
* 15 systemctl list-timers
* 16 // Confirm that Certbot worked
* 17 https://5hackers.tk/






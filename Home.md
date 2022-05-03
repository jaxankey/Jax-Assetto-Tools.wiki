# Overview
The goal of this project is outlined on the [home page](https://github.com/jaxankey/Jax-Assetto-Tools). In this wiki, you will find basic information about Amazon Web Services, instructions for setting up an Ubuntu Assetto Corsa server, and documentation for a handful of helpful scripts to automate such a server.

# About Amazon Web Services (AWS)
**About:** I choose AWS to host because they have a very fast internet connection, nearly 100% uptime, and solid security measures. I also don't have any personal information on their network and really do not care if someone smashes their server to pieces, either digitally or mechanically. In Canadia and 'Murrica (at least), AWS offers a ["Free Tier"](https://aws.amazon.com/free/), providing one full-time processor, 30GB disk space, plenty of RAM, and 15GB of free outbound bandwidth per month (additional traffic at $0.09 (CAD) per GB). This lasts for 12 months which is a lot of time to see if this kind of solution is right for you. After that, there are other cheaper "VPS" providers (a few bucks a month seems to be the going rate; I've seen as low as ~$2/month, but haven't tried these so won't list them). Or, once you're comfortable with all this, you could take an old laptop and install a minimal Ubuntu to host from home.

**Bandwidth Usage:** Hosting a weekly event with 10-15 drivers (two 40-minute heats, qualifying, and a 24/7 practice server) uses a few GB of outbound bandwidth per month. With the server set to 18 Hz refresh rate (plenty), we measured that ~10 cars use ~170 KiB/s, meaning a solid hour of racing uses about 630 MB. For N clients, the server must send N people N packets each, so this data rate should nominally scale as N *squared*, meaning 24 clients should use at most ~4 GB/hour, while a handful of people randomly practicing during the week use essentially nothing. Additionally, Kunos' AC server does some optimization, sending less information for cars that are farther away, meaning N-squared is a generous upper bound (and Server Manager Premium does even more it seems). To get a sense of potential cost beyond 15 GB, if you get 40 people to race a full hour 5 times a month, the N-squared upper bound is about 50 GB or ~$5 CAD. This is competitive with my favorite hosting company, [GTX Gaming](https://www.gtxgaming.co.uk/), which provided me 24 slots for about $5-$6 CAD a month (note these could be *fully utilized 24/7*; it's a very different pricing model!). I switched to AWS because we do weekly races and I wanted to automate everything (using the scripts in this repository!) to encourage participation and drastically reduce my work and mental load!

**AWS Configuration:** I will not include much information about how to set up and access an AWS server (Amazon will do a better job of this), except to say that you need to create an "EC2 Instance", and mine is configured with the following:
 * A `t2.micro` instance with Ubuntu Linux on it
 * SSH login enabled using an identity file (\*.pem) generated and downloaded from the AWS web interface

In principle, the rest of this document will work with any Ubuntu- or Debian-based Linux server, and can be readily adapted to other operating systems. 



# Vanilla Assetto Server on Ubuntu

Once we have a remote Ubuntu server with `ssh` access via an identity file, we can login with a command like `ssh -i "C:\local\path\to\identity_file.pem" username@blah-blah` (AWS provides this command via the "Connect" button associated with your instance, under "SSH Client"). To get a nice version of `ssh` on a Windows machine, I recommend [Cygwin](https://cygwin.com/): run the installer, and make sure to include the latest `OpenSSH` package; then the Windows console will have these command. Note this comes with `scp`, which allows for uploading over `ssh` connections (used by the content uploader!), but for simple file transfers you can also use something like [FileZilla](https://filezilla-project.org/), connecting via "SFTP" with the same identity file.

Once we are logged in via `ssh`, we can install the Assetto Corsa server using `steamcmd`, which is available in the "multiverse" respositories. To install `steamcmd`:

```console
username@blah-blah:~$ sudo add-apt-repository multiverse
username@blah-blah:~$ sudo dpkg --add-architecture i386
username@blah-blah:~$ sudo apt update
username@blah-blah:~$ sudo apt install lib32gcc-s1 steamcmd 
```

Then open the steam console with 
```console
username@blah-blah:~/steam$ steamcmd +@sSteamCmdForcePlatformType windows
```
and install the AC server:
```console
Steam> force_install_dir ./assetto
Steam> login <username>
Steam> app_update 302550  
Steam> exit
```

Note I have occasionally had trouble launching `steamcmd` on an Ubuntu instance with 512 MB RAM, likely because I had too many other things running at the same time. If you find it is killing for no obvious reason, try rebooting your instance and ensure you have the bare minimum system running before trying again. Don't worry, though; once you have the AC server installed, you don't need this any more.

Next, we check the directory `~/steam/assetto/cfg/` (e.g. by typing `ls ~/steam/assetto/cfg`) for configuration files. We can view / edit the `server_cfg.ini` file with `nano ~/steam/assetto/cfg/server_cfg.ini` (or use relative paths). To get the server running, I recommend only changing the variable `NAME` to something that will be easy to find in the Kunos list. Also look for and note the values of `UDP_PORT`, `TCP_PORT`, and `HTTP_PORT`, so you know what ports you need to open. On my AWS server, I ended up opening firewall ports `TCP/UDP 9600` and `TCP 8081` using the web interface (instance page -> "Security" -> link below "Security Groups" -> "Edit Inbound Rules"), but you can also use a tool like `ufw` or something fancier to configure your firewall. If you're running a home server, also make sure any routers etc are forwarding these ports to the right computer.

Finally, change to the assetto directory, and start the server:

```console
username@blah-blah:~/steam$ cd assetto
username@blah-blah:~/steam/assetto$ ./acServer
```

Now go find and try to connect to the server! You will see information logged to the running terminal as server events happen. 

If you want the server to continue running after you logout, first kill the current server with `ctrl`+`c`, then use the command

```
username@blah-blah:~/steam/assetto$ ./acServer &> ~/acServer.log &
```

Here, `&>` redirects the output to the file `~/acServer.log`, which we can view with `cat ~/acServer.log` or `nano ~/acServer.log` as above. The last `&` ensures this will continue to run after we log out. Make sure the log file doesn't have any (serious) errors (some warnings are normal), and check that you can find the `acServer` process with the command `htop` (installed with `sudo apt install htop`). 

If you want to stop the server, you can do so from `htop`, or run a command like

```console
pkill acServer
```



# Other Tools (incomplete; library still evolving fast!)

## Uploader

I've used several server managers, and they're all clunky. All my server settings are the same every week except for the tracks and cars. Also, for pickup races, skins cannot be assigned to drivers, so they may as well just be random. As such, I wrote one that let's me do everything I need in one click. More to come...

![alt text](https://raw.githubusercontent.com/jaxankey/Jax-Assetto-Tools/main/screenshots/uploader.png)

* Python installation & libraries
* Relies on 7-zip on home machine and server: Windows needs a path

7-zip on ubuntu
```
sudo apt update
sudo apt install p7zip-full
```
(may need to add universe with `sudo apt-add-repository universe`)

## Discord Monitor
```
sudo apt install pip
pip install discord python-dateutil
```


## Google Signup Sheet



## Race Starter



## Crontab
Set the server's local timezone, restart crontab, verify local timezone settings:
```
sudo dpkg-reconfigure tzdata
sudo service cron restart
timedatectl
```
Then edit your crontab with `crontab -e` and add lines like these to send warnings about upcoming races etc:
```
30 19 * * SUN /home/assetto/ac-weekly/jax-assetto-tools/helpers/discord-send.py /home/assetto/ac-weekly/discord-messages/qual-1-hour.ini
30 20 * * SUN /home/assetto/ac-weekly/jax-assetto-tools/helpers/discord-send.py /home/assetto/ac-weekly/discord-messages/qual-open.ini
```
More to come...


# Securing an Ubuntu Server (a little)

Below are some extra steps I took to lock things down a little bit.

## Forbid Root Access
It's apparently dangerous to allow root users to log in, and is much safer to have normal users using `sudo` to make system modifications. I believe my Ubuntu server doesn't have a root user that can log in, but just to be safe, we disable it:
```
sudo nano /etc/ssh/sshd_config
```
Uncomment and edit the line so it looks like
```
PermitRootLogin no
```
Save it and restart sshd with
```
systemctl restart sshd
```

## Change the SSH Port
Anyone trying to attack SSH will try port 22 first, so we may as well change it to something random. _**Be sure to open this port on any firewalls or else you will not be able to access your server!**_ For AWS, this is done via the web interface in the `Security` tab of your instance, and we will also do this in `ufw` below. To change the SSH port, again edit the `sshd_config` file:
```
sudo nano /etc/ssh/sshd_config
```
Uncomment and edit the `Port` line so it looks like
```
Port 23490
```
Where `23490` can be any random [unused port](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers) that matches the one you forwarded through your firewall. Save this file and restart sshd with
```
systemctl restart sshd
```
To log in, you will now need to specify the port; for `ssh`, include `-p 23490` to match whatever you put in there, so the command will look something like 
```
ssh -p 23490 -i "C:\local\path\to\identity_file.pem" username@blah-blah`
```

## Disable IPV6, Because Why Not
My server doesn't have an IPV6 address, and it's always better to reduce the "surface" exposed to the internet.
```
sudo nano /etc/sysctl.conf
```
Add these lines to the end
```
# disable ipv6 on the system
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```
Save the file and then update with
```
sysctl -p
```
and verify with
```
cat /proc/sys/net/ipv6/conf/all/disable_ipv6
```
which should return a 1.


## Enable Firewall and Limit SSH Attempts
For me, AWS already provided some kind of firewall external to my system. However, this does not do anything to prevent "brute force" attacks trying to guess my key and get lucky. Since I use key files, this step may ultimately not be necessary, but it will at least blacklist people who keep uselessly slamming into the SSH port. To enable the "Uncomplicated Firewall" (UFW),
```
sudo ufw enable
```
With this running, you will need to enable all the Assetto server ports. For me (and by default), this looks like
```
sudo ufw allow 9600 comment 'Assetto main data'
sudo ufw allow 8081/tcp comment 'Assetto http data'
```
I also have the laps website (see above) running on port 7777, so I added
```
sudo ufw allow 7777/tcp comment 'Laps server'
```
Most importantly, you will need to open the ssh port (!). For this, it's a good idea to limit ip addresses to 6 failed ssh attempts in 30 seconds, to reduce the risk of brute force password hacks. If your ssh port is 23490, this looks like
```
sudo ufw limit 23490/tcp comment 'my x-treeeeeeme ssh port rate limit'
```
To check the status,
```
sudo ufw status
```
Make sure this is right, or you're gonna get locked out of your instance! :)

# ACSM Premium (notes to me)
To avoid launch warnings:
```
sudo sysctl -w net.core.wmem_default=2000000
sudo sysctl -w net.core.wmem_max=2000000
sudo sysctl -w net.core.rmem_default=2000000
sudo sysctl -w net.core.rmem_max=2000000
```
Server options:
 * Enable content manager wrapper for monitor to know who is online.
 * Enable start event on reboot for uploader.
 * Seems to need a full restart after uploader (in addition to uploader's restart) or provides false information.

# Ramnode Ubuntu 20.04 (notes to me)
* It's possible Ramnode oversells the CPU, RAM, or SSD a bit too much, or doesn't have a strong enough / uncluttered uplink. We see a few race-wide glitches per race, usually.

## Create an instance with the web interface
From [cloud.ramnode.com](https://cloud.ramnode.com):
* Create a new key, copy the private string and paste it into a local text file `yourkeyname.pem`.
* Create a new instance using Ubuntu Server 20.04 Cloud as the image, including your ssh key. The "Cloud" image is "modern" way to create a semi-minimal instance very quickly. The one extra process is `/usr/sbin/qemu-ga`, which will, when you (manually) take a snapshot, freeze the file system so the snapshot is accurate. It does some other helpful stuff I think, but isn't a heavy load. 

## Configure the server as root

### 1. Log in
Login as root with your key file with a command like
```
ssh -p 22 -i "C:\path\to\yourkeyname.pem" root@ip.address.of.your.instance
```
where `ip.address.of.your.instance` can be found on the [cloud.ramnode.com](https://cloud.ramnode.com) web interface. Do not log out of this until all the steps below are completed, or you might lock yourself out and have to start over. :)

### 2. Remove unnecessary packages and update
I like to get rid of unused packages, especially those that have a process running in the background. You can check these out with the command `htop`. I'll update the command below as I remove packages:
```
apt purge snapd cloud-init
apt autoremove
```
It's probably a good idea to update everything now, too:
```
sudo apt update
sudo apt upgrade
```
I left the existing config files when asked (twice).

### 3. Create a user account
Creating a new user is simplest with
```
adduser yourusername
```
Follow the prompts and use a strong password (recommend using [Bitwarden](https://bitwarden.com/)!), though we will eventually disable this. This will create the user folder `/home/yourusername`. If you want this user to have `sudo` (i.e., admin) privileges,
```
usermod -aG sudo yourusername
``` 
If you want users with `sudo` privileges to not need to enter their password when using `sudo`, edit the configuration file with
```
visudo
```
and make the `%sudo` line look like
```
%sudo ALL=(ALL) NOPASSWD:ALL
```
Save this file with `ctrl`+`s` then `ctrl`+`x` (the menu at the bottom will remind you of this).

### 4. Authorize key login over ssh

In the user folder, create the `authorized_keys` file with
```
mkdir /home/yourusername/.ssh
nano /home/yourusername/.ssh/authorized_keys
```
and add one _**public**_ key (e.g. `ssh-rsa BUNCHOFRANDOMCHARACTERS...`) per line; each of these will be allowed to log in to this account. Lines starting with `#` and empty lines are ignored. You can copy public keys from the [cloud.ramnode.com](https://cloud.ramnode.com) web interface. Save the file (`ctrl`+`s` and `ctrl`+`x`) and, using a separate terminal, test that the login works with
```
ssh -p 22 -i "C:\path\to\yourkeyname.pem" yourusername@ip.address.of.your.instance
```
If it does not ask you for a password, it is working. 

###5. Disable ssh password authentication

It's then a good idea to disable ssh password authentication to avoid brute force attacks by editing `/etc/ssh/sshd_config` with
```
sudo nano /etc/ssh/sshd_config
```
making sure the `PasswordAuthentication` line looks like
```
PasswordAuthentication no
```
and the `ChallengeResponseAuthentication` line looks like
```
ChallengeResponseAuthentication no
```
It is also a good idea to disable root login over ssh by making sure the `PermitRootLogin` line looks like
```
PermitRootLogin no
```
Save (`ctrl`+`s` and `ctrl`+`x`) and restart the ssh server with
```
sudo systemctl restart ssh
```

### Enable Firewall

It's a good idea to only allow traffic on ports you use, to reduce the chances of a successful attack. I use "Uncomplicated Firewall" (`ufw`) for this, first allowing the precious, precious `ssh` port:
```
sudo ufw allow 22/tcp comment 'ssh'
```
Then I enable the firewall with
```
sudo ufw enable
```
After this, I verify the right port is open with `sudo ufw status`, then, _leaving the existing connection open_, I try to log in on a second terminal, to make sure I can still connect. THEN I add the other rules for the AC server, e.g.
```
sudo ufw allow 8772/tcp comment 'server manager default web interface'
sudo ufw allow 8081/tcp comment 'Assetto default http info port'
sudo ufw allow 9600 comment 'Assetto default data ports (tcp/udp)'
```
Note limiting the ssh port caused me some problems executing scripts in quick succession with the uploader.

### (Optional) Dynamic DNS

If you get tired of manually typing your server IP or are worried that the IP address may change from time to time, you can use a Dynamic DNS service, such as [Duck DNS](https://duckdns.org) to give you a "persistent" web address, such as `myfancyservername.duckdns.org`. The DuckDNS site has easy instructions for setting this up on a linux server.
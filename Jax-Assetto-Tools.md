# Jax Assetto Tools (incomplete; library still evolving fast!)

## Uploader

Note this section assumes you're using AC Server Manager Premium. I left the vanilla server code as an option, but no longer test it. If you want to set up a vanilla server, please let me know.

I've used several uploaders, and they're all clunky & time consuming. I just want to choose the track and carset then click "go". I don't want to worry about manually randomizing liveries and getting the number of pitboxes right, making sure it's scheduled correctly, etc. The "Uploader" program provided in this repository enables single-click sequential execution of the following operations (all optional):

 * Running an arbitrary pre-upload command
 * Reconfiguring the server files, with the chosen car set, track, and maximum pitbox count
 * Updating the race date to the current week
 * Pulling custom liveries from a google drive folder to the local content folder
 * Creating a custom livery pack for the currently chosen car set
 * Packaging all the required content (including the liveries) and uploading
 * Cleaning out the old server content
 * Opening URLs at the end, such as the one that re-indexes or restarts the practice server
 * Running an arbitrary post-upload command

There is also a button that only packages / updates the liveries. You can also save and name car sets (used by the monitor below!), create profiles for multiple servers, and send data from one to the other.

... but you have to do some legwork to configure it first! After we launch it!

### 1. Launch uploader.py or uploader.exe

The bleeding-edge version of the uploader is the python file `uploader.py`, which can be run with any python installation having the appropriate libraries. The only non-standard libraries that might need installation are `pyperclip` and `dateutil`, both of which can be installed with `pip` (you will see which ones you need by trying to run `uploader.py`). You can also get the slowly-evolving (and hopefully more stable!) standalone executable from the [releases](https://github.com/jaxankey/Jax-Assetto-Tools/releases) section. That's just a double-click run. 👍 

2. Create and configure a profile

The first time you run uploader, it will ask you to create a new profile, and present you with the `Settings` tab:

![Settings Tab](https://github.com/jaxankey/Jax-Assetto-Tools/blob/main/screenshots/uploader-settings.png)

There is a lot going on here, but you can just go down them one by one. Most are self-explanatory, and if you hover your mouse over any item it will tell you more information, but here is a summary of each:

 * **Mode:** This changes how the uploader behaves. It's a very different process for Server Manager Premium and the vanilla server. In this section we only discuss the "Server Manager" option, so please select that ;).
 * **SSH Login, Port, and Private Key File:** These are identical to what you use for normal `ssh` access.
 * **Local Assetto Path:** You must provide the local path to your AC installation, specifically the folder containing the `content` folder.
 * **Remote Assetto Path:** You must provide the remote path as well. Note this path is configured in `config.yml` (see above) and the folder itself is only created after you first run the server. It must also contain a `content` folder.
 * **Remote Championship JSON:** To allow users to register, you must configure and download a "Championship". From the web interface's top menu, click `Championships` and select `Create New`. Configure it how you want (I make it "open" so people who didn't sign up can still race), but definitely enable the sign up form. In the "Class" section you can pick any car or group of cars; it doesn't matter because it this will be overwritten. When everything looks how you want it, click `Add an Event`. Configure the event as you see fit (noting that the car entries will be overwritten), and then click `Finish Creating Championship` at the bottom. Tada, you now have a championship with one event, perfect for a weekly race. If you look at the address bar in your browser, you will see the championship's internal name, which is a bunch of random characters after the last `/`, e.g., `http://your.server.address:8772/championship/8c360cea-7f38-47b3-a66d-fbd670a3e583`. If you look in the server's json folder (I use the actual folder `json`), you will find a `championships` folder containing a `.json` file with the same name. Paste the full path to this json file into the `Remote Championship JSON` field, and click `Download` to save this information locally. This is what will be edited and re-uploaded every week. Note you cannot use this file after an event has started; it gets all janked up!
 * 





![alt text](https://raw.githubusercontent.com/jaxankey/Jax-Assetto-Tools/main/screenshots/uploader.png)

## Discord Monitor

To make the server compatible with monitor, from the Server Manager webpage, go to `Server Options` and make these changes:
 * Enable content manager wrapper for monitor to know who is online.

## (Vanilla) Google Signup Sheet and Automatic Race Starter

For vanilla AC server, it is possible to have a very simple google spreadsheet that everyone uses to reserve a car, though custom skins are not possible while still allowing unregistered people / latecomers to race. I also have scripts for scraping this signup sheet, populating the config files with the right cars, and then starting the race. This was well-developed and quite efficient, but we switched to Server Manager Premium to get custom liveries and stopped developing this before it was documented. If you want to set this up, let me know at [LoPeN](https://discord.me/LoPeN) and I'll help you out (generating docs as we go).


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




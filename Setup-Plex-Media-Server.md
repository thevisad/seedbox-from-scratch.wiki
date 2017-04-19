Follow the following steps to setup Web-Access of Plex Media server

Plex Home Media Web App Setup

After you have installed Plex, open your web browser and point to http:/Your-WebServer-IP:32400 and do following steps to configure it:

http://Your-WebServer-IP:32400/web
Step 1:Sign UP before Login 
After you have access to the web interface of Plex Media Server make sure to Sign Up and set your username email ID and Password to login as.
(http://i.imgur.com/WUcRzGp.png)

Plex Sign In

Step 2: Enter Your Pin to Secure Your Plex Media Home User
(http://i.imgur.com/AEDa4dv.png)


Plex User Pin

Now you have successfully configured your user under Plex Home Media.

(http://i.imgur.com/dR0U5uv.png)
Welcome To Plex

Open UP Plex Web App to the internet

As we have seen in our Plex media home page that it indicates that "You do not have permissions to access this server". Its because of we are on a different network than the Server computer.

Plex Server Permissions

Now we need to resolve this permissions issue so that we can have access to server on the devices other than the hosted server by doing following setup.

Setup SSH Tunnel for Windows System to access Linux Server

First we need to set up a SSH tunnel so that we can access things as if they were local. This is only necessary for the initial setup.

If you are using Windows as your local system and server on Linux then we can setup SSH-Tunneling using Putty as shown and then connect the ssh to your server

Plex SSH Tunnel

Once you have the SSH tunnel set up:

Open your Web browser window and type following URL in the address bar.

http://localhost:8888/web
The browser will connect to the server and load the Plex Web App with same functionality as on local.
Agree to the terms of Services and start
Agree to Plex term

Now a Web-Accessible fully functional Plex Home Media Server is ready to add new media libraries, channels, playlists etc.

PMS Settings
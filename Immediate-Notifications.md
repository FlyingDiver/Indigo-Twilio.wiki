#  *** UNDER REVISION ***

There are two methods for getting immediate notifications in Indigo for incoming SMS messages.  The first uses the [HTTPd-2 Plugin](http://www.indigodomo.com/pluginstore/222/).  This method requires setting up port forwarding on your router, but does not require entering your Indigo remote access username and password in the Twilio console.  The second method uses the Indigo Reflector service, which does not require port forwarding on your router.  But it does require storing your Indigo remote access credentials on the Twilio servers.

### Immediate Notifications using the HTTPd-2 plugin

Set up the HTTPd-2 plugin per it's GitHub page.  Create a server device (http or https) per the instructions.  Set up port forwarding as required for that server's port.

Go to your Twilo phone number dashboard: https://www.twilio.com/console/phone-numbers/dashboard. Click on the Twilio number you want notifications for. Under Messaging, make sure it's configured for Webhooks/TwiML. Then enter: 

`https://<httpd_user>:<httpd_password>@<ddns name>:<httpd_port>/setvar&twilio_ping=yes`

in the URL field with "HTTP GET" selected. Put in your HTTPd-2 plugin username and password, and the DDNS name or static IP for your home router.  Make sure you're using the username/password pair specifically for the HTTPd-2 device, not the ones for the Indigo server.

Then set up a trigger for that HTTPd-2 device's twilio_ping state changing to "yes". In the actions for the trigger, execute the Twilio "Check for Messages" action, and then set the twilio_ping variable to False (or anything other than True, really).


Now, anytime an inbound SMS is received by the Twilio servers, that URL will be fetched. That will cause HTTPd plugin to sent a broadcast message to all plugins that register for it (which the Twilio plugin does starting with version 7.2.0).  Receipt of the "twilioCheck" message will cause the Twilio plugin to check all numbers for new messages.

### Immediate Notifications using the Indigo Reflector or direct inbound port mapping

The second method requires that your Indigo installation is accessible via HTTP. You can either use the Indigo Reflector or you can set up port forwarding to the Indigo Web Server port 8176 (default).  This method also requires that you have your Indigo remote login credentials (username and password) stored on the Twilio servers. 

First, you need to install a Indigo Web Server (IWS) plugin. The Twilio plugin's GotHub repository includes a simple IWS plugin. You can get the files from the repository, or by downloading the source files ZIP file.  The IWS plugin is not contained in the .indigoPlugin.zip file.  After downloading the new files, copy the "twilio" folder to your /Library/Application Support/Perceptive Automation/Indigo X.Y/IndigoWebServer/plugins directory. 

See http://wiki.indigodomo.com/doku.php?id=indigo\_6\_documentation:iws\_plugin\_guide for more information. 

You must to restart the Indigo server to enable the IWS plugin.

Create a variable called "twilio\_ping", set it to "False". Then set up a trigger for that variable changing to "True". In the actions for the trigger, execute the Twilio "Check for Messages" action, and then set the twilio_ping variable to False (or anything other than True, really).

Next, go to your Twilo phone number dashboard: https://www.twilio.com/console/phone-numbers/dashboard. Click on the Twilio number you want notifications for. Under Messaging, make sure it's configured for Webhooks/TwiML. For inbound messages, use

`https://<user>:<password>@<reflector>.indigodomo.net/twilio/ping`

in the URL field with "HTTP GET" selected. Put in your Indigo remote access username and password, and your reflector subdomain name.

Now, anytime an inbound SMS is received by the Twilio servers, that URL will be fetched. That will cause the ping method in the twilio IWS plugin to be called. Which will set the twilio_ping variable to true. Trigger on change for that variable. Done.
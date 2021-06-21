#  *** UNDER REVISION ***

There are two methods for getting immediate notifications in Indigo for incoming SMS messages.  The first uses the [HTTPd-2 Plugin](http://www.indigodomo.com/pluginstore/222/).  This method requires setting up port forwarding on your router, but does not require entering your Indigo remote access username and password in the Twilio console.  The second method uses the Indigo Reflector service, which does not require port forwarding on your router.  But it does require storing your Indigo remote access credentials on the Twilio servers.

Independent of method used, the Twilio servers seem to occasionally issue the webhook before messages are ready to be processed. If messages do not seem to be available after the webhook is processed, add a delay (1-3 seconds) to the Check Messages action in your Indigo trigger.

### Immediate Notifications using the HTTPd-2 plugin

Set up the HTTPd-2 plugin per it's GitHub page.  Create a server device (http or https) per the instructions.  Set up port forwarding as required for that server's port.

Go to your Twilo phone number dashboard: https://www.twilio.com/console/phone-numbers/dashboard. Click on the Twilio number you want notifications for. Under Messaging, make sure it's configured for Webhooks/TwiML. Then enter: 

`https://<httpd_user>:<httpd_password>@<ddns name>:<httpd_port>/setvar`

in the URL field with "HTTP GET" selected. Put in your HTTPd-2 plugin username and password, and the DDNS name or static IP for your home router.  Make sure you're using the username/password pair specifically for the HTTPd-2 device, not the ones for the Indigo server.

Then set up a trigger for that HTTPd-2 device's MessageSid state having any change. In the actions for the trigger, execute the Twilio "Check for Messages" action.  You will need to send a text to the Twilio number, causing it to invoke the webhook, before that state will be available in the trigger dialog.

### Immediate Notifications using the Indigo Reflector

Use this URL to trigger a check messages action.  Change USERNAME, PASSWORD, and YOUR-REFLECTOR to the appropriate strings for your installation.

`https://USERNAME:PASSWORD@YOUR-REFLECTOR.indigodomo.net/message/com.flyingdiver.indigoplugin.twilio/check_messages`

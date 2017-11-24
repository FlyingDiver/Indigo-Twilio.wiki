# Twilio

This [Indigo](http://www.indigodomo.com/) plugin integrates [Twilio](http://www.twilio.com) as an [Indigo](http://www.indigodomo.com/docs/overview) custom device . This enables sending and receiving SMS and MMS messages from Indigo.  In addition, this plugin enables outbound voice calls with recorded messages.

Check out the [full documentation](https://github.com/IndigoDomotics/Indigo-Twilio/wiki) for a complete description of how to use the plugin. You can always get the latest release directly from the [GitHub repo](https://github.com/IndigoDomotics/Indigo-Twilio/releases) or from the [Indigo Plugin Store](http://www.indigodomo.com/pluginstore/).

The twilio Python library is now included with the plugin and does not need to be installed separately.  If you have previously installed the library and want to remove it, enter the following command.  You will need to enter your administrator password. This is totally optional.

	sudo pip uninstall twilio
	
### Installation Instructions

1. Download latest release [here](https://github.com/IndigoDomotics/rachio-indigo/releases).
2. Follow [standard plugin installation process](http://wiki.indigodomo.com/doku.php?id=indigo_7_documentation:getting_started#installing_plugins_configuring_plugin_settings_permanently_removing_plugins).

### Usage

To configure the plugin, you need an account with Twilio.  A trial account is free.  See https://www.twilio.com/pricing.

Set up a Twilio account:

1. Go to https://www.twilio.com/try-twilio
1. Fill out form.  I don't think it really matters what you pick in the menus.
1. You need to provide a phone number that can receive SMS messages.  Enter the verification code you get.
1. When you get to the Console, click on the home icon at the top left.
1. Record the SID and Token from this screen.
1. Scroll down to the "# Phone Numbers" section, click on it.
1. Click on "Get Started"
1. Click on "Get your first Twilio phone number"
1. Pick a number.  By default, I think it gives you numbers near the number you used to verify your account.  Make sure you get one that has SMS, MMS, and Voice capability.
1. Record that number.   This number will be yours as long as you want it, but you're limited in what you can do with it as long as your account is a Trial account.

Now that you have an SID, Token, and Twilio number, you can configure the plugin and create a Twilio device.  You create one device for each Twilio number assigned to your account.  Most users will only have one number, but more is certainly possible (and not very expensive).

### Immediate Notifications

I've figured out how to process incoming SMS messages via Twilio without polling. In my testing, Indigo was getting the SMS content about 3 seconds after the SMS was sent to the Twilio number.

This method requires that your Indigo installation is accessible via HTTP. I did my testing using the Indigo Reflector. You may be able to get this to work with direct connections using port mapping, but I don't do that so I might not be able to help. This also requires that you have your Indigo remote login credentials (username and password) stored on the Twilio servers. I deemed this acceptable since I can use HTTPS to connect from Twilio to the reflector, and the reflector uses an encrypted connection to Indigo.

First, you need to install a Indigo Web Server (IWS) plugin. The Twilio plugin includes a simple IWS plugin. After downloading the new plugin, copy the "twilio" folder to your /Library/Application Support/Perceptive Automation/Indigo X/IndigoWebServer/plugins directory. 

See http://wiki.indigodomo.com/doku.php?id=indigo\_6\_documentation:iws\_plugin\_guide for more information. You will need to restart the Indigo server to enable the plugin.

Create a variable called "twilio\_ping", set it to "False". Then set up a trigger for that variable changing to "True". In the actions for the trigger, execute the Twilio "Check for Messages" action, and then set the twilio_ping variable to False (or anything other than True, really).

Next, go to your Twilo phone number dashboard: https://www.twilio.com/console/phone-numbers/dashboard. Click on the Twilio number you want notifications for. Under Messaging, make sure it's configured for Webhooks/TwiML. For inbound messages, put something like 

https://\<user>:\<password>@\<reflector>.goprism.com/twilio/ping

in the URL field with "HTTP GET" selected. Put in your Indigo remote access username and password, and your reflector subdomain name.

Now, anytime an inbound SMS is received by the Twilio servers, that URL will be fetched. That will cause the ping method in the twilio IWS plugin to be called. Which will set the twilio_ping variable to true. Trigger on change for that variable. Done.

### Broadcast Messages

    MessageType: messageReceived 
    Returns dictionary:
    {
    	'messageFrom':  	<text string>,
		'messageTo': 		<text string>,
		'messageText': 		<text string>
	}
	
    MessageType: messageSent 
    Returns dictionary:
    {
    	'messageFrom':  	<text string>,
		'messageTo': 		<text string>,
		'messageText': 		<text string>
	}
	
**PluginID**: com.flyingdiver.indigoplugin.twilio
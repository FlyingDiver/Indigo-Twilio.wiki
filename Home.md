# Twilio

This [Indigo](http://www.indigodomo.com/) plugin integrates [Twilio](http://www.twilio.com) as an [Indigo](http://www.indigodomo.com/docs/overview) custom device . This enables sending and receiving SMS and MMS messages from Indigo.  In addition, this plugin enables outbound voice calls with recorded messages.

Check out the [full documentation](https://github.com/FlyingDiver/Indigo-Twilio/wiki) for a complete description of how to use the plugin. You can always get the latest release directly from the [GitHub repo](https://github.com/FlyingDiver/Indigo-Twilio/releases) or from the [Indigo Plugin Store](http://www.indigodomo.com/pluginstore/).

The twilio Python library is now included with the plugin and does not need to be installed separately.  If you have previously installed the library and want to remove it, enter the following command.  You will need to enter your administrator password. This is totally optional.

	sudo pip uninstall twilio
	
### Installation Instructions

1. Download latest release [here](https://github.com/FlyingDiver/Indigo-Twilio/releases).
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
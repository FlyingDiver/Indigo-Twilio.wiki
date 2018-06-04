Version 7.2.0 has a new action for executing a Twilio Studio Flow using the REST API.

# Flow Example - Outbound Call with responses to Indigo

This example flow will call the specified phone number, speak the given text, then wait for the user to press one digit key.  Then an http request will be made to a designated URL.  In this example, I'm using the HTTPd plugin on my Indigo server. This requires port forwarding through your router to the HTTPd plugin port, and a (probably DDNS) domain name for your network.

You must have a working Twilio account with the Twilio plugin already configured for at least one voice capable phone number.

1. Go to https://www.twilio.com/console/studio/dashboard
2. Click the big red circle plus sign to create a new Flow.  Name it whatever you want.
3. Select "Start from Scratch".
4. Drag a "Make Outgoing Call" widget to the field.
5. Drag a connection from the Trigger's REST API output to the input of the call_1 widget (top left corner).
6. Drag a "Gather Input on Call" widget to the field.
7. Drag a connection from the call_1 "Answered" output to the input of gather_1 widget.
8. Enter "{{flow.data.message}}" in the TEXT TO SAY box.  This will be the contents of the message field in the Twilio action (Step 17).  Or just put static text here and leave the message field blank.
9. Set "STOP GATHERING AFTER" to 1 digit.
1. Drag an "HTTP Request" widget to the field.
7. Drag a connection from the gather_1 "User Pressed Keys" output to the input of http_1 widget.
1. Set the Request Method of gather_1 to GET.
2. Enter the request URL.  Depending on the setup of the HTTPd plugin, it will be similar to "http://username:password@your.ddns.domain:5555/setvar".
3. Add two HTTP Parameters.  First is "twilio_auth", "{{flow.data.auth}}". Second is "twilio_option", "{{widgets.gather_1.Digits}}".  If you've renamed the gather_1 widget to something else, change the value string as well.  Both of the keys here can be changed, it will just effect the names of the variables created/set by the HTTPd plugin.
4. Optionally, add "Say/Play" widgets to the Success and Fail output connections to read a message to the user.  ![Flow Diagram](https://github.com/FlyingDiver/WikiDocs/blob/master/Flow%20Diagram.jpg)

5. Go back to the Twilio Studio Dashboard.  Copy the SID for the Flow you just created.

6. In Indigo, create an Action Group with a Twilio "Place Flow Request" action in it.  Specify the phone number to be called, and paste in the SID you copied from the Twilio dashboard.

7. Execute the Action Group.

If all goes well, you will get two new variables in the HTTPd folder:  httpd_twilio_auth and httpd_twilio_option.  Use these to execute whatever Indigo actions you want.

When I have time I will update this page to include speech recognition for the Gather step.
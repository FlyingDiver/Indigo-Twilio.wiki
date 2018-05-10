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
7. Drag a connection from the call_1 "Answered" output to the input of gather_ new widget (top left corner).
8. Enter "This is Indigo.  Press or say 1 or 2." (or similar) in the TEXT TO SAY box.
9. Set "STOP GATHERING AFTER" to 1 digit.
1. Drag an "HTTP Request" widget to the field.
7. Drag a connection from the call_1 "Answered" output to the input of gather_ new widget (top left corner).


![Flow Diagram](https://github.com/FlyingDiver/WikiDocs/blob/master/Flow%20Diagram.jpg)
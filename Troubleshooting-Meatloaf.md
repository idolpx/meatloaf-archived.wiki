# Tell me where it hurts

Meatloaf using the D32 Pro is a very simple device, but sometimes assembling one does not go as planned. Here's how some things you can do to narrow down the issue.

***Note:** Just to mention again, Meatloaf is in heavy beta right now. Some things here (and in life) are subject to change. The best place to go for help is the support channel in the Meatloaf Discord. There's lots of help there

The best thing you can do first is to connect Meatloaf to your computer and watch the debug window. You can initiate a connection by finding the COM port Meatloaf is using and creating a serial connection.

There are free terminal programs such as Putty that can assist.

![putty](https://github.com/idolpx/meatloaf/assets/15715523/0258571d-1135-4fb5-baed-a8e18e902c47)

Set your baud rate to 46800 and initiate the connection.

![Meatloaf PuTTY](https://github.com/idolpx/meatloaf/assets/15715523/6b605585-a4b8-48fe-b560-50a37374de16)

Once connected, verify that your SSID is has connected correctly.

Also, you can view which IP address Meatloaf is using. You can put this address into a browser and get a status. The built in webserver is in beta, so many options if any are not available. Take note of this, because the vision is to use a web interface to conifgure Meatloaf.

![Firefox](https://github.com/idolpx/meatloaf/assets/15715523/73513d91-6c71-478c-8e05-e6d2d6f160cf)



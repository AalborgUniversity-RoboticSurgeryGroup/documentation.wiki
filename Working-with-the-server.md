# Working With the da Vinci Server
There is a couple of good reasons to use the server in stead of your own computer to control the da Vinci robot. The server is mounted in the rack with the LabVIEW controllers and connected into the same Ethernet switch, so network delays should be minimal. Furthermore, the video grabbers from the endoscope is plugged into the server, so if you need vision; you need the server. It has a lot of computing power and is dedicated to this sole purpose. Lastly, we will keep the computer up to date but only perform updates on a monthly basis, so sporadic updates will not break your code.

## Connecting to the server
You can connect to the server via ssh from your own laptop if you have been approved to use the server. If you would like to be approved contact Simon. The server is located at _surgery-srv.lab.es.aau.dk_. To connect; in a terminal, run:

    $ ssh surgery-srv.lab.es.aau.dk

### Logging into the server from the server console
If you would like to use the server console, you can use the guest login and ssh into your user from there.

Alternatively, when you ssh into the server from a remote client, a temporary user is created on the server, and you can log into your server from the login screen.

### Your files on the server
When you log into the server, your AFS folder is mounted on your home directory. This way you can edit the files on your own computer and execute them on the server.
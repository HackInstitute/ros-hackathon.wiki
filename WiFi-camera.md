## WiFi camera

During Hackathon workshop we will have [Edimax IC-3115W](https://github.com/HackInstitute/ros-hackathon/blob/master/IC-3115W_Manual.pdf) camera to use with AmigoBot.  
It's WiFi IP camera with option to send images to FTP server.

Camera have special DC cable to connect to AmigoBot accessory power port (AUX Serial).

Camera will be connected to WiFi network:  
SSID: AmigoBosch  
Key: All those fancy little robots!  
WPA2-PSK  
gateway: 10.0.126.1  
netmask: 255.255.255.0  

To access camera directly you can use it's IP in web browser.  
IP adress will be written in camera box.  
User: admin  
Password: 1234  

There will be FTP server available to send images.  
To access live stream from the camera you can type: http://IP_adress_of_camera:/snapshot.cgi

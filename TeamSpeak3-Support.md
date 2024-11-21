## Web Admin Settings
Use the admin panel to add your TS3 server, making sure you selectto TeamSpeak3

![image](https://github.com/user-attachments/assets/2f4084a7-4b9a-4a29-be01-7ed990e770fe)

Save your admin server query password to /includes/teamspeak3/inc_ts3_settings.php<br>
The same file can be used to change the icon set you are using and/or adjust cache settings<br>
![image](https://github.com/user-attachments/assets/7a3c5b60-6b7f-40be-9158-5edee49c3290)


## TeamSpeak3 Server Settings
Add your web server's IP address to your TeamSpeak3 server's query_ip_allowlist.txt file also make sure it's NOT listed in the query_ip_denylist.txt file.
<br>
Restart your server to apply the settings.

![image](https://github.com/user-attachments/assets/098c6a1b-eaf5-4ee3-b80c-469a5b9356ef)

## Adding New Icon Packs
To add your own icons pack create a folder under hlstatsimg\teamspeak3 with the name of the icon pack<br>
and add the below icons to that folder. 16x16px is recommended and they must be .png.<br>
To activate the icon pack, adjust the $ts3_icon_pack variable in /includes/teamspeak3/inc_ts3_settings.php (pictured above)<br>

* away.png
* channel_green.png
* channel_red.png
* channel_yellow.png
* default.png
* group_100.png
* group_200.png
* group_300.png
* group_500.png
* group_600.png
* hardware_input_muted.png
* hardware_output_muted.png
* input_muted.png
* moderated.png
* output_muted.png
* player_off.png
* player_on.png
* register.png
* server_green.png
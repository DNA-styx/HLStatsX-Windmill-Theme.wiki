
![image](https://github.com/user-attachments/assets/3ad87d78-dd36-4872-b0bd-6f4a295a43e2)

Details of your Steam Group Chat is queried from Steam hourly.

## Set up
![image](https://github.com/user-attachments/assets/c65ba14d-e02b-4c70-9e69-a243e02d3069)

- Server Name: This is just a placeholder, actual server name is pulled from Steam
- Server: Enter your Steam Group's ``groupID64`` (details below)
- Password & Ports: Not used
- Public Notes: Enter any notes that you want to appear beside the entry
- Server Type: Select ``Steam Group`` 

Ensure the web server has read/write access (777) to the cache file located at ``includes\steamgroup\memberslist.xml``

## How to find your Steam Group's ID 

To find your Steam group ID, first get the URL of your steam group. It will look something like:<br>
``https://steamcommunity.com/groups/nameofgroup``<br>

Then append the following to the end of the URL:<br>
``/memberslistxml/?xml=1``<br>

Which will give you something like the following:<br>
``https://steamcommunity.com/groups/nameofgroup/memberslistxml/?xml=1``

It will then show you some XML code, at the top of which will have your Steam groups ID, for example:<br>
`<memberList>`

`<groupID64>103249292485930254</groupID64>`

Copy the numbers out of the groupID64 tags, that is your Group's ID.<br>

## Sources
- https://partner.steamgames.com/documentation/community_data
- https://my.logicservers.com/knowledgebase/78/How-to-find-a-Steam-Group-ID.html

![image](https://github.com/user-attachments/assets/39a891bb-92d8-44a2-83a8-687204362c46)

## Set Up
To include Discord voice channel create a invite to a voice channel that next expires.
Adjust the voice channel permissions to allow guests access.

![image](https://github.com/user-attachments/assets/fb2646c5-b986-4f53-b711-9c593a2e2228)

![image](https://github.com/user-attachments/assets/e4e41478-dc3d-4fbe-9a92-44d29331b9d5)

Using the Admin panel->Manage Voice Servers add a Discord server.<br>
Enter just the last part of the invite URL in the "Server IP or Hostname" field

![image](https://github.com/user-attachments/assets/1a0e3338-5c03-497e-bf79-0ff8338b61af)


## Exclude Bots

By default Bots are included in the 'Slots' count.<br>
To remove them from the count open "\includes\discord\inc_discord_settings.php" and change $discord_number_of_bots to the number of bots you normally have in the voice channel.

![image](https://github.com/user-attachments/assets/5228cea6-4258-4ba5-bed3-923e54a75aaa)

## Troubleshooting

If the Discord API does not return any data, normally due to the invite being invalid or having expired, then a 'invalid' button is displayed.

![image](https://github.com/user-attachments/assets/bf375cbb-68ee-40ee-b05d-93e67484d483)

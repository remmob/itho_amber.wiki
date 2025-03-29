### Notifications
This automation will send a notification to an mobile device that uses the  
Home Assistant companion app.  

And a persist notification in the notifications side menu.
![notifications](images/notifications.png)

![persist](images/persist.png)   

Copy the contens from [heatpump_notifications.yaml](https://github.com/remmob/itho_amber/blob/main/Automations/Notifications/heatpump_notifications.yaml) to the automations section in your configurations file.  
Replace the (YOUR_UNIQUE_ID_HERE) with a unique id.  
And the (YOUR_DEVICE_HERE) with your device that is using the companion app.  

Alternatively you can change the title or edit the message accordingly
If you do not want to use the persist notifications or the notification  
to the app, just delete that service section from the automation.

![image](images/title.png)  test

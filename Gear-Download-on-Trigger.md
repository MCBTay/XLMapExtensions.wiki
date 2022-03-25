## Description
This allows you to add a url to a trigger that when the skater enters, it will download a piece of gear and install it directly to the players gear folder. 

**Example:** When the player completes Aarons THUG mission "Impress Muska" and Muska throws his board to the player, that board actually appears in the players gear folder. You could also create a skateshop in your map where people pick gear from that is exclusive to your map. 

## Properties
- **Image Download URL** - This is the URL to download the image from.  Ideally needs to be a direct link to the file.  We had trouble getting Google Drive to work but various image hosting platforms (like Imgur) should be able to give you a direct link.
- **Download Path** - The path you'd like to download the gear image to.  This path is **relative** to the user's Gear folder (usually `C:\Users\<username>\Documents\SkaterXL\Gear`).  If the path you enter here does not already exist in the user's folder structure, the script will create it.
  - **Example:** If you enter `Temp` here, the file would be downloaded to `C:\Users\<username>\Documents\SkaterXL\Gear\Temp`.  If you leave this field blank, the file will be downloaded to the root of the user's Gear folder (`C:\Users\<username>\Documents\SkaterXL\Gear`).
- **Download Filename** - This is the filename to write to disk when saving the image.  Remember to also include the file extension!

![image](https://user-images.githubusercontent.com/1085747/159531928-204c796b-6f43-418a-a410-9f246884fcde.png)
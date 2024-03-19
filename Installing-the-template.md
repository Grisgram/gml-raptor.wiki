# Template Folder Setup
GameMaker has a folder setting for where the project templates are stored.
You can find it in File -> Preferences -> Paths

![image](https://user-images.githubusercontent.com/19487451/174782164-2640ded3-bc5f-4e55-8fa6-dbf386243a65.png)

Set this folder to your desired destination, you don't have to stick with the GameMaker default,<br/>and then extract the `gml-raptor-template-x.y.zip` project template from this repository to the folder set here.

## Take care about correct folders
Many people struggle with unzipping and the resulting folder structure. Make sure, your _project templates_ folder looks like this and inside the folder, the template files are directly visible, without any additional subfolders, as shown in the picture below:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/cc9fdad2-8e8f-46b0-aa90-b748e791fdd3)


# Running the install script
You will find **two command scripts** (one for Windows, one for Linux) after extracting the zip.<br/>
To have the template show up in your GameMaker Studio, run the script for your OS. It does nothing complicated, just adds a line into the `template_projects` file of the GameMaker settings.

> [!IMPORTANT]
> **NOTE: Please close your GameMaker Studio before running the script!**

## Create a game project from the template
![image](https://github.com/Grisgram/gml-raptor/assets/19487451/39e89022-55b4-4c53-a1fd-8b3c92df9b7b)

Having the template in place, you simply click on `New` at the start screen of GameMaker,<br/>
switch the template view to `User Templates`, and the raptor logo of the template should appear.

Click it, set a name and folder for your project, and you're ready to go!

Continue in [[Project Template Overview]].
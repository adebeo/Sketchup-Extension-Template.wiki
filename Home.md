Welcome to the Sketchup-Extension-Template wiki!

# To create a new extension

## 0 - clone the repo on local destop
## 1 - rename adebeo_extensionName.rb:
	adebeo should be the coder name
	extensionName should be the extension name

        change inside this name of "extensionName" . this name is the name that you will see inside Sketchup in the extension manager.



## 2 - rename adebeo_extensionName folder

## 3 - inside adebeo_extensionName/*.rb
	rename Adebeo module
	rename ExtensionName module

## 4 - define controller and toolbar

rename extension module name inside tool bar

All command and toolbar are define in cmdInToolBar.json 
If you set a isToolbar to true You must puts icons files:
-> 64x64 pixel png file  "icon/#{NAMEOFTHEFUNCTION}_BG.png"
-> 32x32 pixel png file  "icon/#{NAMEOFTHEFUNCTION}_SM.png"

 {`  
     'cmd1': # Name of the function`  
     {`  
         'description':'description', #description of the function`  
         'command':'controler', #name of the controler, the new class that will be created inside controler folder`  
         'isMenu':true, if the the cmd is present inside a Menu`  
         'isToolbar':true, if the the cmd is present inside a toolbar`  
         'isContext':true  if the the cmd is present inside a right clic`  
     },`  
     'cmd2', .....   `  
 }`  

## 5 - config and userOption
rename adebeo_extensionName_configuration
change module name inside
Some time extension need parameter.
That could be setup by coder in initialiser.json
That coulb be setup by user with a menu in options.js

## create or update loader file
in the sketchup extension folder 
users/name/appdata/roaming/sketchup/Sketchup release/sketchup/plugin/ loader.rb

add inside

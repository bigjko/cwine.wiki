****Cwine LIVE instructions****

Open up 
https://cwine.herokuapp.com/edit
and https://cwine.herokuapp.com/

That’s the editor and the runtime. The runtime just plays whatever you have saved in the editor

To start, press “LOAD” in the editor to load either the demo project or a project you have previously exported.

To test your project, press "SAVE" to save this project to local storage*. You can now refresh the runtime tab and play through the demo comic.

To export your project, press "EXPORT TO .ZIP". This will include a json file that you can load into the editor if you lose the version in your browser's local storage.

To import a new image, go to the "Images" tab and click "Choose Files". You can select multiple images if you like. These can then be dragged into the editor as either panels or, if you drag them into a panel, balloons.

Each new panel or balloon will automatically have a node on its right hand side. To have Panel 1 automatically display Panel 2 after it, drag a line out from Panel 1's node to the centre of Panel 2. Alternatively, to give the reader a choice, you can drag a line out from multiple balloons within one panel to corresponding subsequent panels.

Panel elements can be sized however you want. It’s by percentage of the panel size; 100% means it would fill out the entire panel. 
In the panel element's properties, either adjust width and height seperately if you want to stretch it, or check “Keep Original Aspect” so you can either adjust width or height and it will maintain the original image’s aspect. 
Leave width and height empty if you want it to resize to the text.                         

PROJECT SETTINGS 
If you click the background in the editor, you get the project configuration in the right-hand pane.

You can set comic width (percentage of screen used), and max width (in  pixels - this takes priority over comic width).
There is width at runtime for 4 x panel-size 1, 2 x panel-size 2, or 1 x panel-size 4. The sizes define the width of the panel, and height will auto-adjust to keep aspect.

You can also set font, font-size and text line-height. default fontsize is 12px, lineheight default is 1.4 (?).




*This will save as a single json object with any images used encoded into it. Cwine cannot currently work directly from the original images you have imported into the editor, so the object will be roughly the same size as the total of all your image sizes
In Chrome, to see Cwine's local data storage size:
in settings > advanced settings > privacy > content settings.. Cookie > All cookies and site data
search for cwine
click it
click indexed database, and it shows you size on disk (careful not to delete it!)

**at time of writing, recommended project settings are 90% and 1600 max pixels. Create a size 4 panel at 1568 pixels (because all panels are automatically given a border at 1% of your max pixels for layout safety), and divide accordingly for other sizes. Save as jpeg to keep file sizes down. The elements should be .png for transparency, and their size shouldn’t be an issue. Their size adjusts itself to whatever text you put in them.
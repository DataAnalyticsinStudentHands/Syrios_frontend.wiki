# Backdrop

Before updating Backdrop, you need to manually delete ALL of the data in Timelines. This is super easy, just a little time consuming. <br />
First you need to select Timelines<br />
  ![Delete timelines](image/strapi_selecttimelines.png)<br />
Then select the all box and click delete.<br />
  ![Delete timelines for realy](image/strapi_timelinesSelectAllAndDelete.png)<br />
Keep doing this until there are no timeline objects left.
  ![No timelines left](image/strapi_notimleinesleft.png)<br />
We are ready to update our data with new information
Create a CSV file with the corresponding backdrop information To do this, you must export your xlsx file into a csv file. Please google how to do that with the editing software of your choice.<br />
**TO NOTE:** CE is positive and BCE is negative. DO NOT mix this up.
<br /> <br />
This is the file we need to export to strapi<br />
  ![CSV extention example](image/csvExtension.png)<br />
After you have gotten your csv file exported, go into the strapi client and click on Import / Export Content<br />
  ![CSV import export button](image/strapi_clickExportAndImportContent.png)<br />
Then set your: <br />
  (1) Import source to upload file <br />
  (2) Your Import Destination to Timelines <br />
  (3) Lastly drag and drop the csv file into the selection area<br />
  ![CSV import data](image/strapi_importDataSelection.png)<br />
Then analyze the CSV file:<br />
  ![Analyze CSV file](image/strapi_importdataanalyze.png)<br />
The next thing to do is to set each field. <br />
  (1) set field to y_date <br />
  (2) set field to start_roman_x <br />
  (3) set field to end_roman_x <br />
  Do the same for eastern states and hellenistic states. Same is true if a different name is present
  ![Select CSV import data](image/strapi_importdataallselections.png)<br />
Lastly, do these final steps and you will be done! <br />
  (1) Uncheck upload as draft <br />
  (2) Click Import data <br />
  ![Upload data](image/strapi_importDataAnduncheckuploadAsDraft.png)<br /> 

# Coins and Events

Setting up coins and events is very simple. First create a coin and/or event in the Coins and/or Events collection under collection types.
Here is a tutorial on how to setup [Events](Events)

Then go to TimelineInfo and hit the plus button:
  ![Strapi timelineinfo](image/strapi_timelineInfo.png)<br />

Pick a component. <br />
  (1) coin_ref_connect is used to draw a connecting line from one coin to another.<br />
  (2) coin_ref_singular is used to draw a singular coin <br />
  (3) event_ref is used to draw an event square<br />
**Note** about the coin_ref_connect. The line will be drawn from the parent coin to the child coin. Order changes how the line looks.
  ![strapi pick component](image/strapi_timelineinfoPickcomponent.png) <br />

Once you have picked a component, write down the x and y values (if you are using connect, do so for both child and parent). <br />
Y values correspond with the y date. **BCE is negative dates, and CE is positive dates!** <br />
X values go from 0 - 100 and you can place along the axis anywhere you like. <br />
  ![strapi coin ref singular](image/strapi_timelineinfocoinrefsingular.png)<br />

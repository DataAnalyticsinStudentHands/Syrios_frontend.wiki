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
# Coin information

## timeline-objects
This is much more complicated than backdrop. <br />
 <br />
First thing required is you need to upload the coin information into timeline-objects. <br />
To do this first select TimelineObjects. <br />
  ![select timeline-objects collection](image/strapi_selectTimeline-objects.png)<br />
Then select add new timline objects
  ![select add new TimelineObjects](image/strapi_add_new_timeline-object.png)<br />
Then create<br />
  (1) Name<br />
  (2) X_pos (this is where it is along the x axis or left and right on the webpage. min is 0, max is 100)<br />
  (3) Y_date (this is where it is along the y axis or up and down on the webpage. min is whatever the minimum value of y_date in the backdrop is. Max is the maximum value of the y_date in the backdrop)<br />
  (4) Select coin
  ![create an entry timeline-objects no Coin yet](image/strapi_addnewtimelineobjectselectionbroadbuthovering_COIN.png )<br />
Then create all the information necessary for the coin's meta data <br />
  ![coin metadata](image/strapi_timelineobjects_coin_createanentry.png)<br />

The data above is used to fill out information on the meta data shown like this:
  ![coin metadata example](image/syrios_timeline_object_coin_metadata.png)<br />

  <br />



## timeline-info
Now you can create values onto the timeline.<br />
This is achieved by going into the single type TimelineInfo and adding a new object. (You may need to scroll down to see the plus sign)<br />
  ![select timeline-info](image/strapi_selecttimeline-info_andadd.png)<br />

<br />
There are two types of coin timeline objects you can use, coin_ref_tree and coin_ref_singular <br />

### coin_ref_singular

Select coin_ref_singular <br />
  ![coin_ref_singular select](image/strapi_selectCoinRefSingular.png)<br />

Select the coin you want to reference. In this case, I am using Antioch AE (bronze) Alexander 1 Balas
  ![coin_ref_singular select the select](image/strapi_select_coin_ref_singular_coinRef_select.png )<br />

Click save once you are done <br />
  ![strapi timelineinfo click save](image/strapi_timeline-info_save.png)<br />

Refresh the timeline and it should show up on the timeline <br />
  ![syrios timeline show coin_ref_singular](image/syrios_timeline_coin_ref_singular_example.png)<br />

### coin_ref_tree

This is how connecting coins work. It's where there is supposed to be a line connecting to another coin.<br />
Select coin_ref_tree <br />
  ![coin_ref_tree select](image/strapi_select_coin_ref_tree.png)<br />

Then select the parent and child you want to use<br />
  (1) This is where the line will come from<br />
  (2) This is where the line will end<br />
In this example I am making the line go from Logo to Test_logo
  ![coin_ref_tree select parent and child](image/strapi_coin_ref_tree_select_parent_child.png)<br />  

Click save once you are done <br />
  ![strapi timelineinfo click save](image/strapi_timeline-info_save.png)<br />

Refresh the timeline and it should show up on the timeline. It will make pretty lines for you!<br />
  ![syrios timeline show coin_ref_singular](image/syrios_timeline_coin_ref_tree_example.png)<br />

# Events

This is incomplete. There is currently no way to create events.

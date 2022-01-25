# Events

Creating and updating events is simple. <br />
<br />
First, go to the Events collection and click add new Event, or click on one of the events to edit them:<br />

![Update / add new event](image/strapi_addOrUpdateEvent.png)<br />
<br />

Then go and fill out all the fields and hit the save button! <br />
![Create and save event](image/strapi_createAndSaveEvent.png)<br />

You are done! <br /><br /><br />



## Tags

![event with all tag colors](image/eventTagColorExamples.png)<br /> <br/>

The 4 tags in this picture are PERSIAN, ROMAN, GREEK, and SYRIA. The way you identify more tags is by listing them with commas. How I got those 4 tags was like this:<br />
![strapi_event_tags](image/strapi_eventTagsExample.png)<br />

Those colors you see for each tag is auto generated. The algorithm looks for the word Persian, Eastern, Roman, or Greek. If true it will assign them a color, otherwise it will default it to the Syria gray color. Here is the current list of colors for tags available:<br /><br />
roman: '#B85828' (red)<br />
greek: '#F2D16B' (yellow)<br />
easternStates / persian: '#7FA87F' (green)<br />
default: '#71797E' (gray)<br />
<br /><br /><br />



## Color

It might seem confusing as to what the color flag does, but it does do something for the timeline atleast. It may do more in the future, but that hasn't arrisen.

![event color](image/eventColorExample.png)<br />
Where it changes in the timeline:
![event on timeline color](image/timelineEventExampleBlueColor.png)<br/><br />

As you can see, the square representing the event on the timeline is now blue! The default color if #f8f8ff, which is an offwhite. You can select ANY color available in the rgb space.<br/>
<br/>
**Here are some colors I recommend:** <br />
<br />
Roman red: #B85828<br />
Greek yellow: #F2D16B<br />
Persian green: #7FA87F<br />
Default gray: #71797E<br />
<br />
Other options: <br />
<br />
You can straight up use an rgb value like so (this is magenta in rgb form):<br />
![magenta as rgb](image/strapi_eventColorMagentaAsRgbExample.png)<br />
<br />
Or you can use a hex code if you like, like how the default field is already represented as #f8f8ff which is an offwhite. <br />
<br />
Lastly, You can just simply say (in lowercase) almost any color! This is the list of colors you can use: <br />
aliceblue <br/>
antiquewhite <br />
aqua <br/>
aquamarine <br/>
azure <br/>
beige <br/>
bisque <br/>
black <br/>
blanchedalmond <br/>
blue <br/>
blueviolet <br/>
brown <br/>
burlywood <br/>
cadetblue <br/>
chartreuse <br/>
chocolate <br/>
coral <br/>
cornflowerblue <br/>
cornsilk <br/>
crimson <br/>
cyan <br/>
darkblue <br/>
darkcyan <br/>
darkgoldenrod <br/>
darkgray <br/>
darkgreen <br/>
darkgrey <br/>
darkkhaki <br/>
darkmagenta <br/>
darkolivegreen <br/>
darkorange <br/>
darkorchid <br/>
darkred <br/>
darksalmon <br/>
darkseagreen <br/>
darkslateblue <br/>
darkslategray <br/>
darkslategrey <br/>
darkturquoise <br/>
darkviolet <br/>
deeppink <br/>
deepskyblue <br/>
dimgrey <br/>
dodgerblue <br/>
firebrick <br/>
floralwhite <br/>
forestgreen <br/>
fuchsia <br/>
gainsboro <br/>
ghostwhite <br/>
gold <br/>
goldenrod <br/>
gray <br/>
green <br/>
greenyellow <br/>
grey <br/>
honeydew <br/>
hotpink <br/>
indianred <br/>
indigo <br/>
ivory <br/>
khaki <br/>
lavender 	<br/>
lavenderblush 	<br/>
lawngreen 	<br/>
lemonchiffon 	<br/>
lightblue 	<br/>
lightcoral 	<br/>
lightcyan 	<br/>
lightgoldenrodyellow 	<br/>
lightgray 	<br/>
lightgreen 	<br/>
lightgrey 	<br/>
lightpink 	<br/>
lightsalmon 	<br/>
lightseagreen 	<br/>
lightskyblue 	<br/>
lightslategray 	<br/>
lightslategrey 	<br/>
lightsteelblue 	<br/>
lightyellow 	<br/>
lime 	<br/>
limegreen 	<br/>
linen 	<br/>
magenta 	<br/>
maroon 	<br/>
mediumaquamarine 	<br/>
mediumblue 	<br/>
mediumorchid 	<br/>
mediumpurple 	<br/>
mediumseagreen 	<br/>
mediumslateblue 	<br/>
mediumspringgreen 	<br/>
mediumturquoise 	<br/>
mediumvioletred 	<br/>
midnightblue 	<br/>
mintcream 	<br/>
mistyrose 	<br/>
moccasin 	<br/>
navajowhite 	<br/>
navy 	<br/>
oldlace 	<br/>
olive 	<br/>
olivedrab 	<br/>
orange 	<br/>
orangered 	<br/>
orchid 	<br/>
palegoldenrod 	<br/>
palegreen 	<br/>
paleturquoise 	<br/>
palevioletred 	<br/>
papayawhip 	<br/>
peachpuff 	<br/>
peru 	<br/>
pink 	<br/>
plum 	<br/>
powderblue 	<br/>
purple 	<br/>
red 	<br/>
rosybrown 	<br/>
royalblue 	<br/>
saddlebrown 	<br/>
salmon 	<br/>
sandybrown 	<br/>
seagreen 	<br/>
seashell 	<br/>
sienna 	<br/>
silver 	<br/>
skyblue 	<br/>
slateblue 	<br/>
slategray 	<br/>
slategrey 	<br/>
snow 	<br/>
springgreen 	<br/>
steelblue 	<br/>
tan 	<br/>
teal 	<br/>
thistle 	<br/>
tomato 	<br/>
turquoise 	<br/>
violet 	<br/>
wheat 	<br/>
white 	<br/>
whitesmoke 	<br/>
yellow 	<br/>
yellowgreen 	<br/>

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
<br />
Other options: <br />
<br />
You can straight up use an rgb value like so (this is magenta in rgb form):<br />
![magenta as rgb](image/strapi_eventColorMagentaAsRgbExample.png)<br />
<br />
Or you can use a hex code if you like, like how the default field is already represented as #f8f8ff which is an offwhite. <br />
<br />
Lastly, You can just simply say (in lowercase) almost any color! The #FFFFFF is the hex code for the color, and the 111,111,111 is the rgb value of the color.<br />
This is the list of colors you can use: <br />
<br/>
aliceblue 	#f0f8ff 	240,248,255<br/>
antiquewhite 	#faebd7 	250,235,215<br/>
aqua 	#00ffff 	0,255,255<br/>
aquamarine 	#7fffd4 	127,255,212<br/>
azure 	#f0ffff 	240,255,255<br/>
beige 	#f5f5dc 	245,245,220<br/>
bisque 	#ffe4c4 	255,228,196<br/>
black 	#000000 	0,0,0<br/>
blanchedalmond 	#ffebcd 	255,235,205<br/>
blue 	#0000ff 	0,0,255<br/>
blueviolet 	#8a2be2 	138,43,226<br/>
brown 	#a52a2a 	165,42,42<br/>
burlywood 	#deb887 	222,184,135<br/>
cadetblue 	#5f9ea0 	95,158,160<br/>
chartreuse 	#7fff00 	127,255,0<br/>
chocolate 	#d2691e 	210,105,30<br/>
coral 	#ff7f50 	255,127,80<br/>
cornflowerblue 	#6495ed 	100,149,237<br/>
cornsilk 	#fff8dc 	255,248,220<br/>
crimson 	#dc143c 	220,20,60<br/>
cyan 	#00ffff 	0,255,255<br/>
darkblue 	#00008b 	0,0,139<br/>
darkcyan 	#008b8b 	0,139,139<br/>
darkgoldenrod 	#b8860b 	184,134,11<br/>
darkgray 	#a9a9a9 	169,169,169<br/>
darkgreen 	#006400 	0,100,0<br/>
darkgrey 	#a9a9a9 	169,169,169<br/>
darkkhaki 	#bdb76b 	189,183,107<br/>
darkmagenta 	#8b008b 	139,0,139<br/>
darkolivegreen 	#556b2f 	85,107,47<br/>
darkorange 	#ff8c00 	255,140,0<br/>
darkorchid 	#9932cc 	153,50,204<br/>
darkred 	#8b0000 	139,0,0<br/>
darksalmon 	#e9967a 	233,150,122<br/>
darkseagreen 	#8fbc8f 	143,188,143<br/>
darkslateblue 	#483d8b 	72,61,139<br/>
darkslategray 	#2f4f4f 	47,79,79<br/>
darkslategrey 	#2f4f4f 	47,79,79<br/>
darkturquoise 	#00ced1 	0,206,209<br/>
darkviolet 	#9400d3 	148,0,211<br/>
deeppink 	#ff1493 	255,20,147<br/>
deepskyblue 	#00bfff 	0,191,255<br/>
dimgray 	#696969 	105,105,105<br/>
dimgrey 	#696969 	105,105,105<br/>
dodgerblue 	#1e90ff 	30,144,255<br/>
firebrick 	#b22222 	178,34,34<br/>
floralwhite 	#fffaf0 	255,250,240<br/>
forestgreen 	#228b22 	34,139,34<br/>
fuchsia 	#ff00ff 	255,0,255<br/>
gainsboro 	#dcdcdc 	220,220,220<br/>
ghostwhite 	#f8f8ff 	248,248,255<br/>
gold 	#ffd700 	255,215,0<br/>
goldenrod 	#daa520 	218,165,32<br/>
gray 	#808080 	128,128,128<br/>
green 	#008000 	0,128,0<br/>
greenyellow 	#adff2f 	173,255,47<br/>
grey 	#808080 	128,128,128<br/>
honeydew 	#f0fff0 	240,255,240<br/>
hotpink 	#ff69b4 	255,105,180<br/>
indianred 	#cd5c5c 	205,92,92<br/>
indigo 	#4b0082 	75,0,130<br/>
ivory 	#fffff0 	255,255,240<br/>
khaki 	#f0e68c 	240,230,140<br/>
lavender 	#e6e6fa 	230,230,250<br/>
lavenderblush 	#fff0f5 	255,240,245<br/>
lawngreen 	#7cfc00 	124,252,0<br/>
lemonchiffon 	#fffacd 	255,250,205<br/>
lightblue 	#add8e6 	173,216,230<br/>
lightcoral 	#f08080 	240,128,128<br/>
lightcyan 	#e0ffff 	224,255,255<br/>
lightgoldenrodyellow 	#fafad2 	250,250,210<br/>
lightgray 	#d3d3d3 	211,211,211<br/>
lightgreen 	#90ee90 	144,238,144<br/>
lightgrey 	#d3d3d3 	211,211,211<br/>
lightpink 	#ffb6c1 	255,182,193<br/>
lightsalmon 	#ffa07a 	255,160,122<br/>
lightseagreen 	#20b2aa 	32,178,170<br/>
lightskyblue 	#87cefa 	135,206,250<br/>
lightslategray 	#778899 	119,136,153<br/>
lightslategrey 	#778899 	119,136,153<br/>
lightsteelblue 	#b0c4de 	176,196,222<br/>
lightyellow 	#ffffe0 	255,255,224<br/>
lime 	#00ff00 	0,255,0<br/>
limegreen 	#32cd32 	50,205,50<br/>
linen 	#faf0e6 	250,240,230<br/>
magenta 	#ff00ff 	255,0,255<br/>
maroon 	#800000 	128,0,0<br/>
mediumaquamarine 	#66cdaa 	102,205,170<br/>
mediumblue 	#0000cd 	0,0,205<br/>
mediumorchid 	#ba55d3 	186,85,211<br/>
mediumpurple 	#9370db 	147,112,219<br/>
mediumseagreen 	#3cb371 	60,179,113<br/>
mediumslateblue 	#7b68ee 	123,104,238<br/>
mediumspringgreen 	#00fa9a 	0,250,154<br/>
mediumturquoise 	#48d1cc 	72,209,204<br/>
mediumvioletred 	#c71585 	199,21,133<br/>
midnightblue 	#191970 	25,25,112<br/>
mintcream 	#f5fffa 	245,255,250<br/>
mistyrose 	#ffe4e1 	255,228,225<br/>
moccasin 	#ffe4b5 	255,228,181<br/>
navajowhite 	#ffdead 	255,222,173<br/>
navy 	#000080 	0,0,128<br/>
oldlace 	#fdf5e6 	253,245,230<br/>
olive 	#808000 	128,128,0<br/>
olivedrab 	#6b8e23 	107,142,35<br/>
orange 	#ffa500 	255,165,0<br/>
orangered 	#ff4500 	255,69,0<br/>
orchid 	#da70d6 	218,112,214<br/>
palegoldenrod 	#eee8aa 	238,232,170<br/>
palegreen 	#98fb98 	152,251,152<br/>
paleturquoise 	#afeeee 	175,238,238<br/>
palevioletred 	#db7093 	219,112,147<br/>
papayawhip 	#ffefd5 	255,239,213<br/>
peachpuff 	#ffdab9 	255,218,185<br/>
peru 	#cd853f 	205,133,63<br/>
pink 	#ffc0cb 	255,192,203<br/>
plum 	#dda0dd 	221,160,221<br/>
powderblue 	#b0e0e6 	176,224,230<br/>
purple 	#800080 	128,0,128<br/>
red 	#ff0000 	255,0,0<br/>
rosybrown 	#bc8f8f 	188,143,143<br/>
royalblue 	#4169e1 	65,105,225<br/>
saddlebrown 	#8b4513 	139,69,19<br/>
salmon 	#fa8072 	250,128,114<br/>
sandybrown 	#f4a460 	244,164,96<br/>
seagreen 	#2e8b57 	46,139,87<br/>
seashell 	#fff5ee 	255,245,238<br/>
sienna 	#a0522d 	160,82,45<br/>
silver 	#c0c0c0 	192,192,192<br/>
skyblue 	#87ceeb 	135,206,235<br/>
slateblue 	#6a5acd 	106,90,205<br/>
slategray 	#708090 	112,128,144<br/>
slategrey 	#708090 	112,128,144<br/>
snow 	#fffafa 	255,250,250<br/>
springgreen 	#00ff7f 	0,255,127<br/>
steelblue 	#4682b4 	70,130,180<br/>
tan 	#d2b48c 	210,180,140<br/>
teal 	#008080 	0,128,128<br/>
thistle 	#d8bfd8 	216,191,216<br/>
tomato 	#ff6347 	255,99,71<br/>
turquoise 	#40e0d0 	64,224,208<br/>
violet 	#ee82ee 	238,130,238<br/>
wheat 	#f5deb3 	245,222,179<br/>
white 	#ffffff 	255,255,255<br/>
whitesmoke 	#f5f5f5 	245,245,245<br/>
yellow 	#ffff00 	255,255,0<br/>
yellowgreen 	#9acd32 	154,205,50<br/>

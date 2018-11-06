# A Pothole Compendium!

Welcome visitors, this nice and cozy Wiki will shortly explain the various functionalities of this Web Compendium Application.

## Coordinates Display

When clicking (left or right) an overlay in the right corner of the page will be displayed showing the geographical coordinates of the click. Clicking this time on the coordinates overlay, such coordinates will be copied to your clip-board!

**The copied format will be "lng E, lat N"**

## Filters Menu

By clicking on the filter shaped icon/object on the top-left corner of the app a side-menu will shown. There you can find various options like:

* Retrieve the known pothole markers by place (Country, Region/State, County/Province, Town/City, and Road) -- **Fields are mutually required in a descending order (top to bottom)**

* Retrieve the known pothole markers near (default in a 100 meters distance) a route from a specified place to another. The route will be coloured with a gradient relative to the proximity with the pothole from green (far from a pothole) to red (the pothole is on the route).

* Some graphical layers display options: choose which markers or layers to set visible: 
  + **Route Layer** -> layer where the searched route will be drawn;
  + ![alt text](https://github.com/mattigabo/PotholeDetectionWebApp/blob/master/src/assets/86cbff.png) **User Defined** -> Marker added by the user in the current session;
  + ![alt text](https://github.com/mattigabo/PotholeDetectionWebApp/blob/master/src/assets/ff8f83.png) **Fetched from our REST Service** -> Marker loaded after a filter operation or selected by the selection tool;
  + ![alt text](https://github.com/mattigabo/PotholeDetectionWebApp/blob/master/src/assets/87cd78.png) **Default Markers** -> Marker previously added in the system and loaded at the app boot up from the REST service; 
  + ![alt text](https://github.com/mattigabo/PotholeDetectionWebApp/blob/master/src/assets/userpositioncolor.png) **User Position** -> Marker that display the user position when the geolocation informations are available.
## Context Menu

By right clicking (long press on mobile) on the [Leaflet](https://leafletjs.com/) geographical map a context menu is shown (on the right side for desktop app and window menu for mobile). The shown Options will trigger the following behaviors:

* **Add Marker** -- I will leave this to your imagination. It does some magic indeed. If the back-end server is unable to fulfill the request an error toast (ham, cheese and mushrooms) is shown.

* **Select Area** -- Similarly the side-menu functionalities this option will retrieve those marker contained in the area you have specified ([the big-red-editable circle powered by](https://github.com/Leaflet/Leaflet.draw) that is shown on clickin'on it).

* **Clear [Insert Here Coins]** -- Well, it cleans. What else?

* **Heatmap** / **Markers** -- This options switches between heatmap ([simpleheat.js](https://github.com/mourner/simpleheat) and [leaflet.heat](https://github.com/Leaflet/Leaflet.heat)) and marker visualization.

That's all folks... .o/

Alessandro Cevoli & Matteo Gabellini
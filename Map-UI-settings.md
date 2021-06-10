
![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)

# Map UI Settings
## Introduction

The **MapmyIndia Maps SDK** for **Flutter** gives developers the ability to adjust certain elements of the map's user interface (UI).
Once a map has been correctly set up, obtain its UISettings object.

Changes to gesture recognition, the compass, the MapmyIndia logo, and attribution can be made once you have the UISettings object.

Changes made to UiSettings are immediately reflected on the map.

# Compass Settings
The Maps SDK contains a compass image, which appears on the map when the map is rotated in any direction.

### Enable/Disable compass
To enable or disable the compass:
~~~dart
MapmyIndiaMap(
  initialCameraPosition: _kInitialPosition,
  compassEnabled: true,
)
~~~

### Gravity of Compass
By default, the compass appears in the upper right hand corner of the MapView.

To set the gravity of compass view:
~~~dart
 MapmyIndiaMap(
  initialCameraPosition: _kInitialPosition,
  compassViewPosition: CompassViewPosition.BottomLeft
)
~~~
There are four possible values:
1. `CompassViewPosition.TopLeft`: To set gravity at top left of the screen.
2. `CompassViewPosition.TopRight`: To set gravity at top right of the screen.
3. `CompassViewPosition.BottomLeft`: To set gravity at bottom left of the screen.
4. `CompassViewPosition.BottomRight`: To set gravity at bottom right of the screen

### Margins of compass
The margins can be adjusted to get it at the desirable place on mapview.
To set the margin of compass view:
~~~dart
MapmyIndiaMap(
  initialCameraPosition: _kInitialPosition,
  compassViewMargins: Point(20, 10),
)
~~~
# MapmyIndia Logo Settings

Default position of MapmyIndia log is Bottom left.

### Margin of Logo

To set the margins of Logo view:
~~~dart
MapmyIndiaMap(
  initialCameraPosition: _kInitialPosition,
  logoViewMargins: Point(10, 12),
)
~~~

# Gestures

## Enable/ Disable Map Rotation Gesture

To enable or disable the map rotation:
~~~dart
MapmyIndiaMap(
  initialCameraPosition: _kInitialPosition,
  rotateGesturesEnabled: false,
)
~~~
## Enable/Disable Map Scrolling Gesture

To enable or disable the map scrolling:
~~~dart
MapmyIndiaMap(
  initialCameraPosition: _kInitialPosition,
  scrollGesturesEnabled: false,
)
~~~
## Enable/ Disable Map Tilt Gesture

To enable or disable map tilt:
~~~dart
MapmyIndiaMap(
  initialCameraPosition: _kInitialPosition,
  tiltGesturesEnabled: false,
)
~~~
## Enable/Disable Zoom Gesture

To enable or disable zoom gesture:
~~~dart
MapmyIndiaMap(
  initialCameraPosition: _kInitialPosition,
  zoomGesturesEnabled: false,
)
~~~
## Set Min & Max Zoom Preference
To set minimum and maximum zoom:
~~~dart
MapmyIndiaMap(
  initialCameraPosition: _kInitialPosition,
  minMaxZoomPreference: MinMaxZoomPreference(4, 18),
)
~~~

![Email](https://www.google.com/a/cpanel/mapmyindia.co.in/images/logo.gif?service=google_gsuite)

Email us at [apisupport@mapmyindia.com](mailto:apisupport@mapmyindia.com)

​

![](https://www.mapmyindia.com/api/img/icons/stack-overflow.png)

[Stack  Overflow](https://stackoverflow.com/questions/tagged/mapmyindia-api)

Ask a question under the mapmyindia-api

​

![](https://www.mapmyindia.com/api/img/icons/support.png)

[Support](https://www.mapmyindia.com/api/index.php#f_cont)

Need support? contact us!

​

![](https://www.mapmyindia.com/api/img/icons/blog.png)

[Blog](http://www.mapmyindia.com/blog/)

Read about the latest updates & customer stories

​

​

>  ©  Copyright  2021.  CE  Info  Systems  Pvt.  Ltd.  All  Rights  Reserved.  |  [Terms  &  Conditions](http://www.mapmyindia.com/api/terms-&-conditions).

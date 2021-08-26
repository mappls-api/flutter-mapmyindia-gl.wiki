![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)
# ELocation Strategy

## Add Marker
To add marker using eLoc:
~~~dart
controller.addSymbol(SymbolOptions(eLoc: "MMI000"));
~~~

## To set Camera to particular eLoc

##### Sdk allows various method to Move, ease,animate Camera to a particular location :

~~~dart
controller.moveCameraWithELoc(CameraELocUpdate.newELocZoom('MMI000', 14));
mapmyIndiaMap.easeCameraWithELoc(CameraELocUpdate.newELocZoom('MMI000', 14));
mapmyIndiaMap.animateCameraWithELoc(CameraELocUpdate.newELocZoom('MMI000', 14));
~~~

## To set Camera to particular eLoc Bound

##### Sdk allows various method to Move, ease,animate Camera to a particular eLoc Bound :

~~~dart
mapController.moveCameraWithELoc(CameraELocUpdate.newELocBounds(['2T7S17', 'MMI000']));
mapmyIndiaMap.easeCameraWithELoc(CameraELocUpdate.newELocBounds(['2T7S17', 'MMI000']));
mapmyIndiaMap.animateCameraWithELoc(CameraELocUpdate.newELocBounds(['2T7S17','MMI000']));
~~~

For any queries and support, please contact: 

![Email](https://www.google.com/a/cpanel/mapmyindia.co.in/images/logo.gif?service=google_gsuite) 
Email us at [apisupport@mapmyindia.com](mailto:apisupport@mapmyindia.com)

![](https://www.mapmyindia.com/api/img/icons/stack-overflow.png)
[Stack Overflow](https://stackoverflow.com/questions/tagged/mapmyindia-api)
Ask a question under the mapmyindia-api

![](https://www.mapmyindia.com/api/img/icons/support.png)
[Support](https://www.mapmyindia.com/api/index.php#f_cont)
Need support? contact us!

![](https://www.mapmyindia.com/api/img/icons/blog.png)
[Blog](http://www.mapmyindia.com/blog/)
Read about the latest updates & customer stories


> © Copyright 2020. CE Info Systems Pvt. Ltd. All Rights Reserved. | [Terms & Conditions](http://www.mapmyindia.com/api/terms-&-conditions).


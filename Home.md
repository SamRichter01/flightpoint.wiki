Welcome to the flightpoint wiki!

I'm just gonna list a bunch of links right now:
* https://docs.spring.io/spring-framework/reference/integration/rest-clients.html
* https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-uri-building.html
* https://stackoverflow.com/questions/44335619/how-to-find-and-replace-in-visual-studio-code-in-just-the-selection-selected-te
* https://reqbin.com/
* https://www.baeldung.com/jackson-object-mapper-tutorial
* https://web.postman.co
* https://www.movable-type.co.uk/scripts/latlong.html

Initial thought was to use something along these lines to calculate the closest plane match.
Normalize state vectors to the bounding box coordinates
*      Convert longitude and latitude to meters
*      Use WGS-84 altitude of device and geometric altitude of plane
* Create rotation vector that describes device orientation
*      Begin with unit vector
*      Rotate in x axis according to Azimuth     
*      Rotate in y axis according to heading
* Create rotation vectors that describe direction from device to each plane
* Identify vector(s) closest to device orientation vector
* Return info 

Instead I'll now calculate the bearings to each plane and find the once closest to the device bearing.
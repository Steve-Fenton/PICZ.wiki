## Example Config

    <!-- Disk path for cache -->
    <add key="PiczCachePath" value="C:\Temp\ImageCache\" />

    <!-- Optional Configuration -->
    
    <!-- Number of hours to keep the images -->
    <!--<add key="PiczCacheDurationHours" value="48" />-->
    
    <!-- The MVC route for the picz controller -->
    <!--<add key="PiczRoute" value="picz" />-->

    <!-- The set of sizes to use -->
    <!--<add key="PiczSizes" value="3000,1500,750,375" />-->

    <!-- Backgrounds breakpoints are n percent smaller than image sizes -->
    <!--<add key="PiczBackgroundAdjustmentPercent" value="10" />-->

    <!-- Set the compression quality, default is 90 -->
    <!--<add key="PiczQuality" value="60" />-->

## Overriding Default Route

Picz uses the following route by default:

    /picz?s=320&p=/image/example.png

You can change this route with the following configuration in your `appSettings`:

    <add key="PiczRoute" value="imgz" />

Make sure you have set the route in your MVC application to match, i.e.

    [Route("imgz")]

## Overriding Default Sizes

Picz uses the following sizes by default:

 - 4000
 - 2500
 - 1024
 - 640
 - 320

You can set your own sizes using the following configuration to your `appSettings`:

    <add key="PiczSizes" value="3000,1500,750,375" />
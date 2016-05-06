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
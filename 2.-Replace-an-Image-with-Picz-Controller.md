You can use Picz wherever you place an image tag.
    
The `img` tag below can be replaced by a call to the Picz HTML helper.

    <img src="~/Content/landscape-mountains-nature-lake.jpeg" alt="Mountain Reflection" /> 

The replacement code is:

    @Html.Picz(
         "~/Content/landscape-mountains-nature-lake.jpeg",
         "100vw",
         new { alt = "Mountain Reflection" })

## More Information

The first argument is simply the URL that you had in the src attribute already:

    "~/Content/landscape-mountains-nature-lake.jpeg"
    
The second argument indicates to browsers what portion of the view the image will take up,
this allows the browser to choose the best image (i.e. if you will take up 50vw, and the view is
600px, it may choose a 300px image size).

    "100vw"

The third argument allows you to set additional HTML attributes, it is recommended that you
set the alt tag as a minimum.

    new { alt = "Mountain Reflection" }
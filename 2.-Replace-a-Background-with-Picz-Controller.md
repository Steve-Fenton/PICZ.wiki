You can use Picz on background images too.

The element before Picz was:

    <div id="picz-001" style="background-image: url(/Content/landscape-mountains-nature-lake.jpeg); background-size: cover; width: 50vw; height: 50vw; margin: 0 auto;">
        &nbsp;
    </div>

Picz is introuduced using the below code:

    @Html.PiczBackground("/Content/landscape-mountains-nature-lake.jpeg", "picz-001")
    <div id="picz-001" style="background-size: cover; width: 50vw; height: 50vw; margin: 0 auto;">
        &nbsp;
    </div>

## More Information
    
The PiczBackground call is placed before the element in question, allowing you to keep full control of the element.
    
The first argument is simply the URL that you had in the style attribute already:

    /Content/landscape-mountains-nature-lake.jpeg

The second argument is the HTML id attribute of the element to target. This must be unique within the document.

    "picz-001"
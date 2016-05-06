Browsers will select from the list of available sizes, making a selection based on the view 
size, and the hint of the image size.

So for example, if the browser was set to 900px wide, it would calculate:

    900px x 100vw = 900px

It would then select the most appropriate image, i.e. the 1024px image.

If your image will be less than full width, you can specify this in the sizes argument:

    @Html.Picz("/image/example.png", "20vw", new { alt = "Responsive Image" })

The example above hints to the browser that the image will be one fifth of the view width.

You can also specify more advanced rules. A common example is where the image will be one-third of the 
view width, except on small devices where it will be the whole width:

    @Html.Picz("/image/example.png", "(min-width: 36em) 33.3vw, 100vw", new { alt = "Responsive Image" })
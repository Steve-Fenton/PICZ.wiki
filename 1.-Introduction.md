You can use Picz wherever you place an image tag, or background image.

Picz works by replacing a simple image tag with one that has a source set at many different sizes. It then handles the requests for the resized images and caches them to disk.

Before:

    IMG TAG -> SOURCE -> YOUR IMAGE

After:

    IMG TAG -> SOURCE SET -> PICZ CONTROLLER -> RESIZED IMAGE

You can use Picz in one of the following ways:

## Using Picz Controller

 - Replace an img tag
 - Replace a background image

## Using Your Own Image Controller

 - Replace an img tag
 - Replace a background image

## How it Works

Using the Picz HTML helper generates a responsive image based on a single image you 
have on your website. The source URLs for all of the image in the responsive image 
set are modified to point at a special controller action that will generate and cache 
images of the correct size.

## HTML Generation

Original:

    <img src="/image/example.png" alt="Unresponsive Image">

Picz HTML Helper:

    @Html.Picz("/image/example.png", "100vw", new { alt = "Responsive Image" })

Generated HTML:

    <img alt="Responsive Image" 
         sizes="100vw" 
         src="/picz?s=320&amp;p=/image/example.png"
         srcset="/picz?s=2500&amp;p=/image/example.png 2500w, /picz?s=1024&amp;p=/image/example.png 1024w, /picz?s=640&amp;p=/image/example.png 640w, /picz?s=320&amp;p=/image/example.png 320w">

The `src` attribute is set to a small version of the image. This has two purposes:

 - Fallback for older browsers
 - Placeholder for fast perceived loading times

The `srcset` contains a list of images for different view sizes, each of the images passes 
through the PiczController for processing.

The PiczController takes each request and serves the file either by generating it for the first time, 
or by delivering it straight from the disk cache.
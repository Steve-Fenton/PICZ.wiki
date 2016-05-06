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
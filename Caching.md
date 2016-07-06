## Cache Duration

Picz used your configured hours to keep images for a certain time. As an alternative, you can pass a short hash for the image, which will provide two benefits:

 - Faster time to live; cached images will be invalidated faster
 - Longer time on disk; generated files will be kept longer, saving you CPU

Simply pass a hash when you call the HTML helper (you may use any method you like to generate the hash).

## Disk Cache Size

Depending on your usage, you may wish to calculate the potential size of the cache.

Here are some examples.

### Big Source File

A common problem is when a user uploads a large source file (much bigger than the size it will be displayed).

Source PNG

    34.4 MB

Size of cache files for ALL sizes (4000, 2500, 1024, 640, 320)

    2.3 MB

Size sent to typical desktop (35 times smaller)

    625.82 KB

Size sent to typical mobile handset (1,780 times smaller)

    19.33 KB

To calculate your cache size where your source files are much bigger than the files you will generate, you'll need to 
generate at least the largest size first - then use that size as a guide.

### Source File Equivalant to Largest Size

If your source file is roughly equivalent to your largest size, you can estimate the cache size as follows.

    Source * 2 = ESTIMATED SIZE

i.e.

    1.4 MB * 2 = 2.8 MB

This example is based on the default sizes (4000, 2500, 1024, 640, 320). Essentially, the 2,500, 1,024, 640, and 320 images 
add up to approximately the same as the 4,000 size image.

Your mileage will vary, depending on your images and the number of sizes you generate.

So you could calculate the total cache size by doubling your total image size - then add some extra capacity as a 
buffer and make sure you monitor disk use.

For enterprise use, you may wish to place the cache files on a separate disk or on a SAN

You may also want to clean out old files (ones that were cached, but are no longer used). You can set this up as 
a scheduled task in Windows, using this [example that was created to delete old IIS log files](https://www.stevefenton.co.uk/2015/07/clean-out-old-iis-log-files/).
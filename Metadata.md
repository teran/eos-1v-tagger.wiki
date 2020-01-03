# How metadata is stored within Camera-native RAW, TIFF and DNG files & some disclaimers

## Proprietary metadata formats

Normally when digital camera makes a shot it stores a lot of information besides picture itself to the image file, for instance it could be (but not limited to):

* timestamp
* GPS
* camera internal settings
* program used to make a shot
* camera details (like name, serial number, etc.)
* lens details (like name, serial number, focus length, etc.)
* flash details (focus length, power, mode, etc.)

and much much more...

But the trick about storing it all in the format used for that. So each camera vendor has their own standard for that, sometimes it could be specific to particular camera even. This standard describe what to store, how to store and where to store.

## Open metadata formats

As opposite to proprietary formats developed & used to handle specific camera metadata open metadata formats should handle more generic cases being usable for each camera. Sometimes this means lacking of some unique but usable things while is developed for digital image capture devices and doesn't have to keep backward compatibility or some custom workflows like film scanning, film tagging, analog camera name, process definition, etc.

## The software addressing analog film metadata storing issue

The lack of such desired things caused the born of some software as an attempt to workaround the issue:

* [exif35](http://exif35.pcfire.net/)
* [AnalogExif](http://sourceforge.net/projects/analogexif/)
* [exif4film](http://codeunited.dk/exif4film/)

All of them reflects the vision of their authors on how it should look like - storing digital metadata related to analog film images. And eos-1v-tagger is not an exclusion, it does the same - tries to reflect not reflectable.

## Trade-offs in eos-1v-tagger

To store the data which is impossible to store in the most readable way eos-1v-tagger involves some trade-offs, here are just some of them with rationale.

### Make & Model fields

eos-1v-tagger supports `-make` & `-model` parameters allows to specicy a custom string as camera vendor and camera mode. Normally these fields are filled by scanner software to set it the device values used to digitize the image. At the same time there's no place specified in EXIF standard to describe the source medium like film, vinyl or cassette. So eos-1v-tagger supposes the scanner is the simpliest device in the chain used to obtain the maximum-possible RAW image from the film and it could be missed from mentioning in the metadata, while film & camera makes more sense. So while the user sets `-make` & `-model` correspoding metadata fields will overwrite the ones filled by the scanner software.

HINT: Pay attention to `-file-source` parameter, which allows to fill `ImageSource` EXIF tag with proper values.

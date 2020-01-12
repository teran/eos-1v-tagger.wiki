# Formats

## Intro

There's a huge amount of raster graphics formats, so huge sometimes it's not so obvious which one to choose. Here I will provide some key features for some popular formats and will try to compare them in the perspective of photo archival storage explaining why it works so in short.

## Disclaimer

This comparison is a quick overview for key features (but all of them for all of the formats). To get more information about each format, what it allows to store and which way please refer to technical documentation for particular format. Here's just overview distorted by cognitive bias.

## JPEG

JPEG provides a good way of storing lossy-compressed (i.e. **with** data loss) graphics. It's "good" because it's lightweight and widely used, so supported by almost any device including some hardware video players, really old mobile phones, etc.

Pros:

* Lightweight
* Widely supported

Cons:

* Quality not enought for post-production color grading & retouch
* No consistency data is stored
* Metadata is stored within the file, so backing up will copy the whole file

Resume:

* JPEG is awesome for sharing images over the Internet: anyone will be able to open it
* It could work some way for edited images which are not going to be changed ever again (but since there's no consistency data disk failure could corrupt them without any notice)
* Totally not work for images which are going to be color graded and/or retouched because of it's lossy nature.

## TIFF

TIFF format is an awesome format allows to store lossless-, lossy- and uncompressed data. It allows to store all the information (while it's lossless or uncompressed) provided by image sensor by addressing up to 16 bits per color channel and allowing to store not RGB-only but Infrared channel also. Which gives crazy possibilies on color grading and retouching. Uncompressed TIFFs have crazy size which is not the best option for archival, lossless-compressed could be more appropriate one. Lossy - good addition, but almost useless in practice.

Pros:

* Lossy-, Lossless- and no compression options
* 16 bits per channel
* (Relatively) wide support

Cons:

* No consistency data is stored
* Metadata is stored within the file, so backing up will copy the whole file

Resume:

* TIFF is good for image post-production editing and exchange between editors.
* It will also work if a customer want to have some source files but you can't provide raw file from camera for some reason.

## DNG (Adobe DNG)

Technically, DNG contains TIFF v6 data so it is TIFF image with some advantages provided by DNG-container allowing to store lossy-, lossless-, uncompressed data, embeding any binary data(RAW files for instance), and allowing to store consistency data (MD5) in container metadata. So it combines all of TIFF features, some of JPEG ones and allows consistency data check.

Pros:

* Lossy-, Lossless- and no compression options
* 16 bits per channel
* (Relatively) wide support
* Consistency data is stored
* Allows embeding proprietary metadata from cameras

Cons:

* Metadata is stored within the file, so backing up will copy the whole file

Resume:

* DNG is like TIFF on steroids
* The same for post-production
* The same for sharing
* Much better for archival

Adobe advices to use it as a replacement for RAW files provided by cameras because their proprietary nature.
But better use case for it could be for everything else except RAW files on archival with its lossy-compression and consistency data stored right in the file. While RAWs could be verified by any other way like `md5sum` while they're normally not changed by software and all the changes are written to sidecar files.

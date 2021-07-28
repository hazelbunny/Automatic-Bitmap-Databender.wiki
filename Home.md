Currently an image must be selected by editing the file itself. In addition there is no system to check for a subdirectory, so one must be made with the same name as the image you are editing. When the script is booted, 9 images appear. The first image is the "source image" configured in the file. This acts as a refresh button for the other 8 images. Once an image is left clicked, it is saved as the new source image. Right clicking an image will save a copy of it. Successive boots of the program using the same file will not conflict.

Requires:
matplotlib
PIL
numpy
pathlib
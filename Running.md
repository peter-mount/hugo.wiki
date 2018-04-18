# Running the image

To run the image on any supported platform you need to use the following in the base directory of your site:

    docker run -it --rm -v $(pwd):/work -u $(id -u) area51/hugo _command..._

where:
* $(pwd) is the current directory
* $(id -u) is your user id - don't do this and the output will have the wrong owner!
* _command_ is the command you want to run, usually hugo

The image is based on alpine linux so you have the default command set available as well as hugo & curl.

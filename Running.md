# Running the image

To run the image on any supported platform you need to use the following in the base directory of your site:

    docker run -it --rm -v $(pwd):/work -u $(id -u) area51/hugo _command..._

where:
* $(pwd) is the current directory
* $(id -u) is your user id - don't do this and the output will have the wrong owner!
* _command_ is the hugo command you want to run

The image is based on alpine linux so you have the default command set available as well as hugo & curl.

**Note:** This is the same if you are on amd64 or arm64 - the latest tag is a multiarch image so docker will download the correct layers for your platform.

## Convenience script

To save time you can create a script to run hugo. Create a new file called hugo.sh with the following content:

    #!/bin/sh
    docker run -i --rm -v $(pwd):/work -u $(id -u) -p 1313:1313 area51/hugo hugo $@

Then mark it as executable with `chmod +x hugo.sh` and place it in your search path.

To get started we needed a DXA 2.0 DXA 2.0 instance with a Model Service, for this we used the latest stable development build of DXA 2.0 (https://github.com/sdl/dxa-web-application-java/releases/tag/DXA_2.0_Sprint_4.6) which contains a new Model API that can convert JSON between R2 and DD4T formats, so we have both available. 

You can find the full build here https://s3-eu-west-1.amazonaws.com/com-sdlproducts-tridion-dev-platform-bucket/latest/binaries/dxa-stable/dxa-develop-141-stable-pi4.5.zip (warning large download of about 450MB) which contains un unsorted DXA "cd-layout". 

It took us roughly 40 minutes to download the build (over a crappy tethered internet connection), unpack it, run the CM installer, setup the Model Service, and publish all required content (we already had access to a fully working Web 8.5 instance on Amazon). 

Parallel of this we got started with building a basic website which would get its content from that Model Service. All source code will be pushed to this repository (following Git Flow in the develop branch). The first results can be found in the client folder https://github.com/sdl/tridionmvp-dxa-js/tree/develop/client
Welcome to the Tridion MVP DXA JS wiki.

On the 2017 Tridion MVP retreat in Portugal we started a plan to setup a quick example of how you would build a DXA website using a JavaScript client side framework. With the intention to show wat currently is possible and identify the gaps that need to be addressed in DXA and SDL Tridion to fully support client side frameworks in the near future.

Here is a photo of the design we drew up by the pool:
![design](https://raw.githubusercontent.com/sdl/tridionmvp-dxa-js/develop/design/design.jpg)

The next steps were setting up a DXA 2.0 instance with a Model Service, for this we used the latest stable development build of DXA 2.0 (https://github.com/sdl/dxa-web-application-java/releases/tag/DXA_2.0_Sprint_4.6) which contains a new Model API that can convert JSON between R2 and DD4T formats, so we have both available. It took roughly 40 minutes to download the build (over a crappy internet connection), unpack it, run the CM installer, setup the Model Service, and publish all required content (we had a fully working Web 8.5 instance). Parallel of this we got started with building a basic website which would get its content from that Model Service. All source code will be pushed to this repository (following Git Flow in the develop branch).

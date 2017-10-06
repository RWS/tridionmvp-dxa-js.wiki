The main design followed from our group decision in what we exactly needed and possibly could a achieve in two days at the MVP retreat in Portugal.

![design](https://raw.githubusercontent.com/sdl/tridionmvp-dxa-js/develop/design/design.jpg)

We decided upon the following:

- a DXA instance with a publicly accessible Model Service (no OAuth security since it is just a prove of concept)
- a DXA-JS website not using any frameworks, to keep it as simple as possible

# research

https://alexatnet.com/model-view-controller-mvc-in-javascript/

simple controller: https://www.codeproject.com/Articles/869488/JavaScript-MVC-Style-Framework-in-Less-Than-Lines

## route handling

    DXAJS.RouteHandler  = function(event){
        event.preventDefault();
        var targetLink = event.target || event.srcElement;
        var urlToRoute = targetLink.getAttribute(“href”);

        // Load data for URL and process MVC
    }

    document.querySelectorAll(‘a[href]:not([href=“”]‘).forEach((link) => {
        link.addEventListener(“click”, DXAJS.RouteHandler, false);
    });


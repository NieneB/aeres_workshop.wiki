# No access token! 

The link `style: 'mapbox://styles/nieneb/cjg3h8yp80oi82rldxukpu0oi',` contains everything what is needed to show the vector tile map:

- The vector tile source. 
- The styling information.
- Fonts and Glyphs

Mapbox Studio's style editor provides the user interface where you can define your map style. Behind the scenes, Studio creates the style.json and hosts it on the Mapbox Styles API when published. This style is then accessible via endpoint to add to your map.

If we use the Mapbox hosting we need an access token. But we can also generate and host this all ourselves! We can do this by making using our own data and making our own `style.json` file.

The style definition is most commonly supplied in a `JSON` format. :link: Mapbox provides good documentation on the [style specifications](https://www.mapbox.com/mapbox-gl-js/style-spec/)

Here we will learn how to make our own style object in JavaScript. 


## The style

The map style itself is written as rules which define its visual appearance using the Mapbox GL Style Specification. It specifies:

* What data to draw: [Sources](#sources)
* What order to draw the data in: [Layers](#layers)
* How to style the data when drawing it: [Layers](#layers)
* Which fonts and icons to use: Glyphs & Fonts

This is the basics of a style:

```js
var mystyle = {
    "version": 8,
    "name": "Mijn eigen Stijl",
    "sprite": "url",
    "glyphs": "url/{fontstack}/{range}.pbf",
    "sources": {...},
    "layers": [...]
}
```
:arrow_forward: Create a style object in your JavaScript `main.js` file. 

```js
var mystyle = {
    "version": 8,
    "name": "Mijn eigen Stijl",
    "sources": {...},
    "layers": [...]
}
```

The 2 most important for now are the `sources` and the `layers`. The sources tell us where our data is coming from. Vector Tiles or GeoJSON data for example. By setting `layers` we can style every separate layer available in the vector tiles and assigning it colours etc. 

In order to use this we need to create a style object in JavaScript and add it to the map definition, instead of the mapbox url. We can also remove the access token now. 

:arrow_forward: Change the mapbox url style into your own style object


```js
var map = new mapboxgl.Map({
        container: 'map',
        style: mystyle,
        hash: true,
        zoom: 11,
        pitch: 60,
        bearing: 62.4,
        center: [ 4.8, 52.4]
    });
```

:arrow_forward: Remove your mapbox access token.

## Sources

For now we start with 1 source, namely our vector tiles that are hosted by PDOK:

```
"sources": {
    "pdok":{
        "type": "vector",
        "tiles":  ["http://geodata.nationaalgeoregister.nl/beta/topotiles/{z}/{x}/{y}.pbf"]
    }
},
```

:arrow_forward: Replace `"sources": {...},` with this source object in the `mystyle` object.

:information_source: The source name we give to it is `pdok` 

:information_source: The type of source is `vector` and the url to the tiles is given. 

## Layers

Next we can create layers, accordingly on what layers are available in the vector data. The first layer is a background layer with the background fill color white. Then we call a `admin` layer which is available in the vector tiles. We apply a filter to the layer in order to get only the province boundaries. 

```
"layers":[ 
        { 
            "id":  "background",
            "type": "background",
            "paint": {
                "background-color":"#FFFFFF"
                }
        },
        {
            "id": "admin",
            "type": "fill",
            "source": "pdok",
            "source-layer": "admin",
            "maxzoom": 22,
            "minzoom": 0,
            "filter": ["==", "lod1", "province"],
            "paint": {
                "fill-color" :"#54D8CC",
                "fill-outline-color": "#ffffff"
            }
        }
    ]
```

:arrow_forward: Add these `layers` to your `style` object.

Replace `"layers": [...]` with the code snippet. 

:information_source: The `"id"` is a custom name you give to the layer. You can give it any name you like.

:information_source: The `"source"` is the name of the source provided in the beginning of the style object. We called it `"pdok"`.

:information_source: The `"source-layer"` is the name of the data layer in the vector tiles. This information is fixed. We provided all the names of the layers for you already. A bit further on we will explain how you can request the vector tile information. 

:information_source: `"type"` is the rendering type of the layer. It can be one of `fill`, `line`, `symbol`, `circle`, `fill-extrusion`, `raster` or `background`. 

:information_source: `"paint"` Default paint properties for this layer.

There are more options you can give to a layer. For example:

 - filter
 - minzoom
 - maxzoom

We can go on and on with adding layers.

:arrow_forward: Also have a look at the [PDOK Vector Tile documentation](https://github.com/PDOK/vectortiles-bgt-brt ) on how the vector tile set is build up.

![pdok tiles 1](https://github.com/PDOK/vectortiles-bgt-brt/raw/master/img/schema_1.png)
![pdok tiles](https://raw.githubusercontent.com/PDOK/vectortiles-bgt-brt/master/img/schema_2.png)

:arrow_forward: Try adding more layers and styling them!

We can also make use of already existing styles. 

:arrow_forward: Have a look at http://geodata.nationaalgeoregister.nl/beta/topotiles-viewer/styles/achtergrond.json to see a complete styling JSON for getting a map of the Netherlands. 

:arrow_forward: Copy this whole object as a variable in your `main.js` and see what happens if you style your map with this. 

## Make a beautiful map visualization. 

:arrow_forward: Try to design a map that goes with a existing project you are working on. Use new fonts and the colors of the housestyle of your project.

:arrow_forward: Think about what is necessary on your map. Do you need a full topographic map for your project or will simple country borders be sufficient? 

:arrow_forward: What is the initial view of your map? Will the user be allowed to scroll and zoom? Set the map settings and view so you control the map. 

:link: Make use of the Mapbox style spec: https://www.mapbox.com/mapbox-gl-js/style-spec/ 

:link: Mapbox also provides a lot of examples: https://www.mapbox.com/mapbox-gl-js/example/simple-map/

:link: and use the  [PDOK Vector Tile documentation](https://github.com/PDOK/vectortiles-bgt-brt ) on how the vector tile set is build up.

:link: Use and copy some inspiration from [this complete style.json](http://geodata.nationaalgeoregister.nl/beta/topotiles-viewer/styles/achtergrond.json)

For inspiration:
:link: Have a look at https://www.mapbox.com/resources/guide-to-map-design-part-1.pdf

## Some styling tips.

* The order of the layers in your `style` is the order of drawing. So first defined layer, "background", is drawn first, the next layer is drawn on top, etc. 
* The labels placing priority is also dependend on the layer order. Layers at the top have less drawing priority, layers at the bottom of the file have more drawing priority!  

![creative](https://media.giphy.com/media/3oEduXdm2gjnrsJBOo/giphy.gif)

In [[MapboxGL js part 3]] we give you more information about the possibilities of styling the map and interaction on the map

* Adding a GeoJSON layer
* Adding multiple sources
* Fill-extrusion
* Interaction
* WebGL support
* Glyphs & Fonts
* Sprites & Icons

:arrow_right: Go to the next step [[MapboxGL js part 3]] for more advanced mapping!

:arrow_right: When you are happy with your map go put it online with [[hosting on github]]! 
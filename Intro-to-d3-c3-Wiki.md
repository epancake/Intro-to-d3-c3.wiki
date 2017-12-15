**Data visualization**

"The idea is to go from numbers to information to understanding." - Hans Rosling

## Definitions:

<a href="https://d3js.org"><img src="https://d3js.org/logo.svg" align="right" hspace="5" vspace="3"></a>

**d3.js: Data Driven Documents:**
"D3.js is a JavaScript library for manipulating documents based on data." - https://d3js.org/

**c3.js: Comfortable Customizable Controllable**
"C3.js is a D3-based reusable chart library" - http://c3js.org/

## Aspirational Examples:
* [New York Times visualization of President Obama's 2013 budget proposal ]( http://www.nytimes.com/interactive/2012/02/13/us/politics/2013-budget-proposal-graphic.html)
* [New York Times Hurricane Irma visualization](https://www.nytimes.com/interactive/2017/09/09/us/hurricane-irma-records.html)
* [New York Times summers getting hotter](https://www.nytimes.com/interactive/2017/07/28/climate/more-frequent-extreme-summer-heat.html)
* [D3.js Github gallery](https://github.com/d3/d3/wiki/Gallery)
* [Mike Bostock examples](https://bl.ocks.org/mbostock)
* [Census Bureau data visualization gallery](https://www.census.gov/dataviz/)

## Getting started with d3:
* Link in your html file: ```<script src="https://d3js.org/d3.v3.min.js"></script>```
* First chart:
```
d3.select('p').text('A Fancy Chart!');

var data = [30, 86, 168, 281, 303, 365]

d3.select(".chart")
  .selectAll("div")
  .data(data)
    .enter()
    .append("div")
    .style("width", function(d) {return d + "px"; })
    .text(function(d) {return '$' + d; })
```

## Getting started with c3:
* Download the source here, add the css and js files to your project: [c3 download](https://github.com/c3js/c3/releases/tag/v0.4.18)
* Pick a chart here: [Chart Examples](http://c3js.org/examples.html)



## Additional Resources
* [3 minute d3 tutorial video](https://scrimba.com/p/pEKMsN/c3kE4Ta)
* [d3 documentation](https://github.com/d3/d3/blob/master/API.md)






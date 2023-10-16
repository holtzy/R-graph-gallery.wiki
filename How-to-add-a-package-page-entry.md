Start by forking the GitHub repository.

Then copy paste the template `TODO.rmd`. The name of the new file must be the name of the package: package_name.Rmd. Example: `patchwork.rmd`

Now update the template with your content.



## Gallery examples
- Find all the charts in the gallery using the package. In VS code, you can open the whole folder and search for `library(package_name)` to find all the occurrences.

- Let's say I found an occurence in a file called `328-hexbin-map-of-the-usa.rmd`. In the code base I can then find a code snippet that displays an image that links to this blogpost. Something that looks like:

```
          <div class="col-md-4 col-sm-6 portfolio-item">
            <a class="portfolio-link" href="328-hexbin-map-of-the-usa.html">
              <div class="portfolio-hover">
                <div class="portfolio-hover-content">
                  <p>Basic Choropleth</p>
                  <hr />
                  <p class="explanation_portfolio">
                    Color each hexagone with a color that represents a numeric
                    value. It's a hexbin choropleth map.
                  </p>
                </div>
              </div>
              <img
                class="img-fluid imgOfPortfolio"
                src="img/graph/328-hexbin-map-of-the-usa3.png"
                alt=""
              />
            </a>
          </div>
```

Find all the above code chunks related with all the blogpost using the library of interest.


- Create a bigger code chunk that groups them all. You must wrap them like this:

```
<section class="bg" id="portfolio" style="padding-top: 10px">
  <div class="container">
    <div id="portfolio-items" class="row">
       ... example 1
       ... example 2
       ...
    </div>
  </div>
</section>
```

- replace the image source path. `img/......` must become `../img/.......`
Before:
```
src="img/graph/328-hexbin-map-of-the-usa3.png"
```

After:
```
src="../img/graph/328-hexbin-map-of-the-usa3.png"
```

- Minify the code with http://kangax.github.io/html-minifier/

Always open your newly created file in your browser. For instance, read `file:///Users/holtzy/Desktop/R-graph-gallery/package/patchwork.html` to check that it looks good.
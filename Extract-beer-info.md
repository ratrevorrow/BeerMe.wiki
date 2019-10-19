## Brief
Find Flying Saucer wiki page [here](https://github.com/ratrevorrow/BeerMe/wiki/Flying-Saucer).
Click on beers and go through the list. Each beer has a description. 

## Problem
We need to be able to automate the process of getting the current beers data along with the description of the beers.

## Solution
Using selenium or another type of method, extract all the beers on the page including the description, and store them to a new file/database.

## Example

After inspecting element after clicking on a beer, the following html is produced:
```
<div ng-repeat="brew in brews | filter:brewFilter | filter:draughtOnlyFilter"
        class="ng-scope">
        <a class="list-group-item ng-binding" href="#"
            ng-click="showDetail($event, brew)">Upland Champagne Velvet
        </a>
        <div ng-show="brew.name == selectedBrew"
            class="beer-detail-accordion hidden-md hidden-lg col-sm-12">
            <h2 class="ng-binding">Upland Champagne Velvet</h2>
            <div class="detail-list">
                <ul>
                    <li class="ng-binding">Brewer: Upland Brewing Company
                    </li>
                    <li class="farid4 ng-binding">Brewery Location:
                        Bloomington, IN United States</li>
                    <li class="ng-binding">Beer Style: Pilsner</li>
                    <li class="ng-binding">Draft or Bottle: draught</li>
                    <li>
                        <div ng-show="detail.stars == 0"
                            class="reviewed-stars empty-stars ng-hide">
                            <i class="fa fa-star-o"></i>
                            <i class="fa fa-star-o"></i>
                            <i class="fa fa-star-o"></i>
                            <i class="fa fa-star-o"></i>
                            <i class="fa fa-star-o"></i>
                        </div>
                        <div class="reviewed-stars">
                            <!-- ngRepeat: i in getReviewStars(detail.stars) track by $index --><i
                                ng-repeat="i in getReviewStars(detail.stars) track by $index"
                                class="fa fa-star ng-scope"></i>
                            <!-- end ngRepeat: i in getReviewStars(detail.stars) track by $index --><i
                                ng-repeat="i in getReviewStars(detail.stars) track by $index"
                                class="fa fa-star ng-scope"></i>
                            <!-- end ngRepeat: i in getReviewStars(detail.stars) track by $index --><i
                                ng-repeat="i in getReviewStars(detail.stars) track by $index"
                                class="fa fa-star ng-scope"></i>
                            <!-- end ngRepeat: i in getReviewStars(detail.stars) track by $index -->
                        </div>
                        <a class="brew-review ng-binding"
                            href="/brew-reviews/17581124"
                            data-brew="17581124">(0 Reviews)</a>
                    </li>
                </ul>
                <div class="detail-description">
                    <p class="ng-binding">&lt;p&gt;In 1902, Walter Bruhn
                        created a recipe for a new pilsener beer named
                        Champagne Velvet. Over the next 50 years it grew to
                        become one of Indiana’s most popular beers. It was
                        “The Beer with the Million Dollar Flavor,” which
                        wasn’t just marketing fluff; it was actually
                        insured with a $1 million policy. Upland
                        reformulated the recipe proudly brings this
                        Midwestern legend back to life. Champagne Velvet
                        has a refreshingly light pilsener body with some
                        sweet complexities given off by the corn malt used
                        in this recipe, making this the perfect lager. It’s
                        smooth and light, but still full of flavor, the
                        perfect everyday beer for craft beer drinkers 5.5%
                        ABV&lt;/p&gt;
                    </p>
                </div>
            </div>
        </div>
    </div>
```
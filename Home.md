# Welcome

The is the Wiki for my World Happiness visualization!

Here, you will find my brain dumps of the project.

## 7.22.2019 Observations

* The data is separated into columns, which rank countries from 1-156. 
* There are 10 columns of data.
* A bar chart won't be the best use of a visualization unless it is used as small multiples to show the rank of a country across all columns -> This can be one feature
* A map is required!
* Since rankings are 1-156, the data can be split into 25ths -> 1-25, 25-50, 51-75, 76-100, 101-125, 126-156. This will be reasonable with having 6 different color indicators. I think splitting the data into quartiles (1-40, 41-80, 81-120, 121-156) may not be descriptive enough. It's hard for people to understand things split into 40s rather than 25s. -> This can be another feature
* Visual design, the left side can have a very large world map that spans the height of the screen.
* Small multiples idea #1: 2x5 where each graph represents one column of data -> beware that this will be 10 x 156 - 1560 bars drawn if using a bar graph. Hovering over a country on the map will highlight its bar & show its rank in each small multiples graph.
* Small multiples idea #2: The bottom of the map can have all 10 of the graphs there instead.
* More to come...
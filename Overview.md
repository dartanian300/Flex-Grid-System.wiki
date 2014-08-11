## Setup ##
All grids must be nested within the `grid` class.  This enables all the styling.

An optional feature within the `grid` class is the `row` class.  Use it to make sure that your rows clear other rows and also to apply `margin-bottom`

## The Grids ##

The Flex Grid Framework is a class-based grid system based on a 12 column layout, meaning that 12 `divs` of 1 column each would span the width of the parent.  It is composed of 2 main grid types:

* Flex Grids
* Responsive Flex Grids

## Flex Grids ##
Flex Grids are the standard type of grid.

To use them, simply type a number - `one` through `twelve` - followed by either `column` or `columns` as 2 separate classes on the same element.

<br />
#### Flex Grid Margins ####

The margins are applied to both the left and the right of the element, meaning that 1/2 the gutter is on each element.

There are 2 classes - `alpha` and `omega` - that are used in conjunction with Flex Grids.

* `alpha` should be applied to the **first** element in a row.  It removes `margin-left`.
* `omega` should be applied to the **last** element in a row.  It removes `margin-right`.

**If you use 12 columns or `class="full columns"`, you do not need to use `alpha` or `omega`.**

<br />
#### Examples ####
**Two Columns** would look like so:

`<div class="two columns alpha"></div> <br /> <div class="two columns omega"></div>`

**Three Columns**

`<div class="four columns alpha"></div>  <div class="four columns"></div>   <div class="four columns omega"></div>`

**Four Columns**

`<div class="three columns alpha"></div>  <div class="three columns"></div>   <div class="three columns omega"></div>`




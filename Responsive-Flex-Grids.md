## Responsive Flex Grids ##
Responsive Flex Grids are the second type of grid.

They are used for resizing elements based on the browser's width.

<br />
#### Usage ####

Flex has 4 semantic sizes it uses to determine the widths of its grids:

* small   
* medium
* large
* xlarge

Each size has a CSS class prefix and default width associated with it.  They are as followed:


* `sm-` 400px
* `md-` 600px
* `lg-` 900px
* `xlg-` 1200px


To use these grids, use one of the above prefixes followed by a number - `one` through `twelve` - with the additional class of either `column` or `columns`.

**Example:** `<div class="sm-twelve columns"></div>`

<br />
#### Responsive Flex Grid Margins ####

The margins are applied to both the left and the right of the element, meaning that 1/2 the gutter is on each element.

Unlike the Flex Grids, **all Responsive Flex Grid elements have margins**.  This is to ensure uniform margins during resizing.

<br />
#### Examples ####
**Two Columns**

    <div class="grid">
        <div class="two columns alpha"></div>
        <div class="two columns omega"></div>
    </div>

**Three Columns**

    <div class="grid">
        <div class="four columns alpha"></div>
        <div class="four columns"></div>
        <div class="four columns omega"></div>
    </div>

**Four Columns**

    <div class="grid">
        <div class="three columns alpha"></div>
        <div class="three columns"></div>
        <div class="three columns"></div>
        <div class="three columns omega"></div>
    </div>

**Sidebar Layout**

    <div class="grid">
        <div class="four columns alpha"></div>   /* sidebar */
        <div class="eight columns omega"></div>  /* content */
    </div>



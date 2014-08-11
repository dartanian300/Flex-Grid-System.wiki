## Responsive Flex Grids ##
Responsive Flex Grids are the second type of grid.

They are used for resizing elements based on the browser's width.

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



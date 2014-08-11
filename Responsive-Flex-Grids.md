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
#### Sizing ####

Flex takes the mobile-first approach and collapses the responsive sizing so that you don't need repetitive classes.

What that means is that **Flex will use the next smallest sizing available**.

**For Example:**

If you have only `sm-twelve columns` on an element, it will always remain that width.

If you add `lg-four`, then it will use the `sm-twelve` sizing for both `sm` and `md`, and then use the `lg-four` sizing for both `lg` and `xlg`.

<br />
#### Responsive Flex Grid Margins ####

The margins are applied to both the left and the right of the element, meaning that 1/2 the gutter is on each element.

Unlike the Flex Grids, **all Responsive Flex Grid elements have margins**.  This is to ensure uniform margins during resizing.

<br />
#### Examples ####
**Two Small Columns on Small and Medium, Two ~50% Columns on Large and xLarge**

    <div class="grid">
        <div class="sm-two lg-six columns"></div>
        <div class="sm-two lg-six columns"></div>
    </div>

**Three Small Columns on Small, Three ~33% Columns on Medium, Large, & xLarge**

    <div class="grid">
        <div class="sm-one md-four columns"></div>
        <div class="sm-one md-four columns"></div>
        <div class="sm-one md-four columns"></div>
    </div>

**Four Columns with Width of Contents on Small, Four ~25% Columns on Medium, Large, & xLarge **

    <div class="grid">
        <div class="md-three columns"></div>
        <div class="md-three columns"></div>
        <div class="md-three columns"></div>
        <div class="md-three columns"></div>
    </div>


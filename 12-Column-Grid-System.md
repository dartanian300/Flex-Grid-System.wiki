Flex is based on a **12 column grid system**.

What this means is that it takes the parent element of the grid and divides it into 12 separate columns.  Flex then has classes that correspond to different numbers of columns resulting in different widths.

In order for a row to span the complete width of the parent, the grids in that row must add up to 12.  However, if you don't want to span the entire width, you don't have to.

If your columns add up to more than 12, the extra will be pushed to the next line.  If they add up to less, there will simply be whitespace for the remaining area.

#### For Example ####

You could have 2 divs of 6 css columns, resulting in 2 columns of ~50% on the page.

OR

You could have 4 divs of 3 css columns, resulting in 4 columns of ~25% on the page.

The possibilities are endless.
## Count the clothes

Add one to a counter each time a piece of clothing goes onto Whitby.

You're still working on the **hat sprite**.

![hat sprite](images/hat-sprite.png){:width="100px"}

## Step 1

Add `1`{:class="block3variables"} to `clothes on`{:class="block3variables"} when the hat goes onto Whitby.

```blocks3
when this sprite clicked
go to x: (-63) y: (-7)
set size to (100) %
+change [clothes on v] by (1)
```

## Step 2

Tick the box next to `clothes on`{:class="block3variables"} in the **Variables** blocks, so that it shows on the stage.

![The ticked box next to clothes on.](images/clothes-on-checkbox.png){:width="250px"}

## Now run your code

Click the **Green Flag** and click on the hat two times to check that `clothes on`{:class="block3variables"} goes up each time.

![The clothes on counter going up when the hat is clicked.](images/step_2.gif){:width="450px"}

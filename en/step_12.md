## Add the outfit to the show

Make the outfit move and pose with Whitby.

## Step 1

Drag the `when I receive`{:class="block3events"} script onto the **outfit sprite** in the **Sprite list**.

## Step 2

Click on the **outfit sprite**.

![outfit sprite](images/outfit-sprite.png){:width="100px"}

## Step 3

Switch to the normal outfit at the start, and show it.

```blocks3
when I receive [showtime v]
+switch costume to (normal v)
go to x: (-300) y: (0)
+show
glide (2) secs to x: (0) y: (0)
wait (1) seconds
switch costume to (pose1 v)
wait (1) seconds
switch costume to (pose2 v)
wait (1) seconds
switch costume to (pose1 v)
wait (1) seconds
switch costume to (pose2 v)
wait (1) seconds
switch costume to (normal v)
```

> [!TIP]
>
> The outfit has costumes with the same names as Whitby's, so the copied blocks work.

## Now run your code

Click the **Green Flag**, dress Whitby and click **Go** to check that Whitby wears the outfit in the show.

![Whitby posing in the outfit.](images/step_12.gif){:width="450px"}

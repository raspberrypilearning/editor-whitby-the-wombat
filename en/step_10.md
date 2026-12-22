## Move Whitby onto the stage

Make Whitby glide in from the left edge when the show starts.

## Step 1

Click on the **Whitby sprite**.

![Whitby sprite](images/whitby-sprite.png){:width="100px"}

## Step 2

Start Whitby off the left edge, then glide to the middle.

```blocks3
+when I receive [showtime v]
+go to x: (-300) y: (0)
+glide (2) secs to x: (0) y: (0)
```

## Now run your code

Click the **Green Flag**, dress Whitby and click **Go** to check that Whitby glides in from the left.

![Whitby gliding in from the left.](images/step_10.gif){:width="450px"}

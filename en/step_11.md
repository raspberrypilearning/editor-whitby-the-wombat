## Make Whitby pose

Switch between the two pose costumes in the middle of the stage.

You're still working on the **Whitby sprite**.

![Whitby sprite](images/whitby-sprite.png){:width="100px"}

## Step 1

Switch to the pose1 costume, then the pose2 costume.

```blocks3
when I receive [showtime v]
go to x: (-300) y: (0)
glide (2) secs to x: (0) y: (0)
+wait (1) seconds
+switch costume to (pose1 v)
+wait (1) seconds
+switch costume to (pose2 v)
```

## Step 2

Do both poses again.

```blocks3
when I receive [showtime v]
go to x: (-300) y: (0)
glide (2) secs to x: (0) y: (0)
wait (1) seconds
switch costume to (pose1 v)
wait (1) seconds
switch costume to (pose2 v)
+wait (1) seconds
+switch costume to (pose1 v)
+wait (1) seconds
+switch costume to (pose2 v)
```

## Step 3

Switch back to the normal costume at the end.

```blocks3
when I receive [showtime v]
go to x: (-300) y: (0)
glide (2) secs to x: (0) y: (0)
wait (1) seconds
switch costume to (pose1 v)
wait (1) seconds
switch costume to (pose2 v)
wait (1) seconds
switch costume to (pose1 v)
wait (1) seconds
switch costume to (pose2 v)
+wait (1) seconds
+switch costume to (normal v)
```

## Now run your code

Click the **Green Flag**, dress Whitby and click **Go** to check that Whitby does both poses two times.

![Whitby switching between the two poses.](images/step_11.gif){:width="450px"}

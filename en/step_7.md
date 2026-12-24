## Make Whitby pose

Switch between two poses in the middle of the stage.

You're still working on the **Whitby sprite**.

![Whitby sprite](images/Whitby-sprite.png){:width="100px"}

## Step 1

Show the first pose.

```blocks3
when I receive [showtime v]
go to x: (-300) y: (0)
glide (2) secs to x: (0) y: (0)
+wait (1) seconds
+switch costume to (pose1 v)
```

## Step 2

Then show the second pose.

```blocks3
when I receive [showtime v]
go to x: (-300) y: (0)
glide (2) secs to x: (0) y: (0)
wait (1) seconds
switch costume to (pose1 v)
+wait (1) seconds
+switch costume to (pose2 v)
```

## Step 3

Show the first pose again.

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
```

## Step 4

Show the second pose again.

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
+wait (1) seconds
+switch costume to (pose2 v)
```

## Step 5

Stand normally at the end.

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

## Step 6

Drag the script onto the **outfit sprite** in the **Sprite list**, so the outfit has the same moves.

## Now run your code

Click the **Green Flag**, dress Whitby and click **Go** to check that Whitby does both poses two times.

![Whitby switching between the two poses.](images/step_7.gif){:width="450px"}

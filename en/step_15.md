## Add a cheer

Play a sound before the last pose.

You're still working on the **Whitby sprite**.

![Whitby sprite](images/whitby-sprite.png){:width="100px"}

## Step 1

Open the **Sounds** tab.

![The Sounds tab in Scratch.](images/sounds-tab.png){:width="450px"}

## Step 2

Click **Choose a Sound** and pick one from the library.

![The Choose a Sound button in Scratch.](images/sounds-choose.png){:width="250px"}

## Step 3

Back in the **Code** tab, add a `start sound`{:class="block3sound"} block before the last pose2 costume and choose your sound.

```blocks3
when I receive [showtime v]
start sound (Dance Snare Beat v)
go to x: (-300) y: (0)
glide (2) secs to x: (0) y: (0)
wait (1) seconds
switch costume to (pose1 v)
wait (1) seconds
switch costume to (pose2 v)
wait (1) seconds
switch costume to (pose1 v)
wait (1) seconds
+start sound (Cheer v)
switch costume to (pose2 v)
wait (1) seconds
switch costume to (normal v)
```

## Now run your code

Click the **Green Flag**, dress Whitby and click **Go** to check that your sound plays before the last pose.

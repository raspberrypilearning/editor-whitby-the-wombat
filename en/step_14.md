## Add music

Play a sound when the show starts.

## Step 1

Click on the **Whitby sprite**.

![Whitby sprite](images/whitby-sprite.png){:width="100px"}

## Step 2

Open the **Sounds** tab.

![The Sounds tab in Scratch.](images/sounds-tab.png){:width="450px"}

## Step 3

Click **Choose a Sound** and pick one from the library.

![The Choose a Sound button in Scratch.](images/sounds-choose.png){:width="250px"}

## Step 4

Back in the **Code** tab, add a `start sound`{:class="block3sound"} block to the start of the show and choose your sound.

```blocks3
when I receive [showtime v]
+start sound (Dance Snare Beat v)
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
wait (1) seconds
switch costume to (normal v)
```

## Now run your code

Click the **Green Flag**, dress Whitby and click **Go** to check that your music plays.

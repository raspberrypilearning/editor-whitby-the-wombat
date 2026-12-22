## Change the colour of the outfit

Make the outfit match the colour of the clothes.

You're still working on the **outfit sprite**.

![outfit sprite](images/outfit-sprite.png){:width="100px"}

## Step 1

Change the colour of the outfit when the `colour`{:class="block3events"} message is received.

```blocks3
+when I receive [colour v]
+change [color v] effect by (25)
```

## Step 2

Take away the colour when the game starts.

```blocks3
when green flag clicked
hide
+clear graphic effects
```

## Now run your code

Click the **Green Flag**, click **Colour**, dress Whitby and click **Go** to check that the outfit is the same colour as the clothes.

![Whitby posing in a coloured outfit.](images/step_13.gif){:width="450px"}

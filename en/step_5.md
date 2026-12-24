## Change the colour of the clothes

Try different colours with the **Colour** button.

## Step 1

Click on the **colour sprite**.

![colour sprite](images/colour-sprite.png){:width="100px"}

## Step 2

Send the `colour`{:class="block3events"} message when the button is clicked.

```blocks3
+when this sprite clicked
+broadcast (colour v)
```

> [!TIP]
>
> The clothes already have code that changes their colour when they receive the `colour`{:class="block3events"} message.

## Now run your code

Click the **Green Flag**, put some clothes on Whitby, then click **Colour** to check that the clothes change colour.

![Whitby's clothes changing colour.](images/step_5.gif){:width="450px"}

## Count each piece of clothing once

Stop the count going up when the hat is clicked again.

You're still working on the **hat sprite**.

![hat sprite](images/hat-sprite.png){:width="100px"}

## Step 1

Put the hat code inside an `if then`{:class="block3control"} block.

```blocks3
when this sprite clicked
+if < > then
go to x: (-63) y: (-7)
set size to (100) %
change [clothes on v] by (1)
+end
```

## Step 2

Run the blocks only when the hat is not touching Whitby.

```blocks3
when this sprite clicked
if <not <touching (Whitby v)?>> then
go to x: (-63) y: (-7)
set size to (100) %
change [clothes on v] by (1)
end
```

> [!TIP]
>
> The hat is only touching Whitby when Whitby is already wearing it.

## Now run your code

Click the **Green Flag**, then click on the hat two times to check that `clothes on`{:class="block3variables"} only goes up the first time.

## Dress Whitby

Count each piece of clothing once, then give the same code to the other clothes.

You're still working on the **hat sprite**.

![hat sprite](images/hat-sprite.png){:width="100px"}

## Step 1

Add a check around the hat code.

```blocks3
when this sprite clicked
+if < > then
go to (Whitby v)
set size to (100) %
+end
```

## Step 2

Only move the hat if Whitby is not already wearing it.

```blocks3
when this sprite clicked
if <not <touching (Whitby v)?>> then
go to (Whitby v)
set size to (100) %
end
```

## Step 3

Count the hat as one piece of clothing on Whitby.

```blocks3
when this sprite clicked
if <not <touching (Whitby v)?>> then
go to (Whitby v)
set size to (100) %
+change [clothes on v] by (1)
end
```

## Step 4

Drag the script onto the **top sprite**, the **trousers sprite** and the **shoes sprite** in the **Sprite list**.

![Dragging a script onto another sprite in the Sprite list.](images/copy-script.png){:width="450px"}

## Now run your code

Click the **Green Flag**, then click on each piece of clothing to check that Whitby gets dressed.

![Whitby wearing the hat, top, trousers and shoes.](images/step_2.gif){:width="450px"}

## Dress Whitby

Copy the hat code to the top, trousers and shoes.

## Step 1

Drag the `when this sprite clicked`{:class="block3events"} script onto the **top sprite** in the **Sprite list**.

Do the same for the **trousers sprite** and the **shoes sprite**.

![Dragging a script onto another sprite in the Sprite list.](images/copy-script.gif){:width="450px"}

## Step 2

Click on the **top sprite**.

![top sprite](images/top-sprite.png){:width="100px"}

## Step 3

Change the numbers so that the top goes onto Whitby's body.

```blocks3
when this sprite clicked
if <not <touching (Whitby v)?>> then
go to x: (-58) y: (13)
set size to (100) %
change [clothes on v] by (1)
end
```

## Step 4

Click on the **trousers sprite**.

![trousers sprite](images/trousers-sprite.png){:width="100px"}

## Step 5

Change the numbers so that the trousers go onto Whitby's legs.

```blocks3
when this sprite clicked
if <not <touching (Whitby v)?>> then
go to x: (-58) y: (9)
set size to (100) %
change [clothes on v] by (1)
end
```

## Step 6

Click on the **shoes sprite**.

![shoes sprite](images/shoes-sprite.png){:width="100px"}

## Step 7

Change the numbers so that the shoes go onto Whitby's feet.

```blocks3
when this sprite clicked
if <not <touching (Whitby v)?>> then
go to x: (-61) y: (2)
set size to (100) %
change [clothes on v] by (1)
end
```

## Now run your code

Click the **Green Flag**, then click on each piece of clothing to check that Whitby gets dressed.

![Whitby wearing the hat, top, trousers and shoes.](images/step_4.gif){:width="450px"}

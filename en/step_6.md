## Show the Go button

Make the **Go** button appear when Whitby is wearing all four pieces of clothing.

## Step 1

Click on the **go sprite**.

![go sprite](images/go-sprite.png){:width="100px"}

## Step 2

Start the count at `0`{:class="block3variables"} each time the game starts.

```blocks3
when green flag clicked
hide
go to x: (170) y: (-145)
+set [clothes on v] to (0)
```

## Step 3

Make the button wait before it shows.

```blocks3
when green flag clicked
hide
go to x: (170) y: (-145)
set [clothes on v] to (0)
+wait until < >
+show
```

## Step 4

Wait until `clothes on`{:class="block3variables"} is `4`{:class="block3operators"}.

```blocks3
when green flag clicked
hide
go to x: (170) y: (-145)
set [clothes on v] to (0)
wait until <(clothes on) = (4)>
show
```

## Step 5

Untick the box next to `clothes on`{:class="block3variables"} to hide it from the stage.

## Now run your code

Click the **Green Flag** and put all the clothes on Whitby to check that the **Go** button appears.

![The Go button appearing when Whitby is dressed.](images/step_6.gif){:width="450px"}

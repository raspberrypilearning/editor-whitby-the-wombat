## Show the Go button

Make the **Go** button appear when Whitby is fully dressed.

## Step 1

Click on the **go sprite**.

![go sprite](images/go-sprite.png){:width="100px"}

## Step 2

Start with no clothes counted.

```blocks3
when green flag clicked
hide
go to x: (170) y: (-145)
+set [clothes on v] to (0)
```

## Step 3

Show the button after a wait.

```blocks3
when green flag clicked
hide
go to x: (170) y: (-145)
set [clothes on v] to (0)
+wait until < >
+show
```

## Step 4

Wait until Whitby is wearing all four pieces of clothing.

```blocks3
when green flag clicked
hide
go to x: (170) y: (-145)
set [clothes on v] to (0)
wait until <(clothes on) = (4)>
show
```

## Now run your code

Click the **Green Flag** and put all the clothes on Whitby to check that the **Go** button appears.

![The Go button appearing when Whitby is dressed.](images/step_4.gif){:width="450px"}

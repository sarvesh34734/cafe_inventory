# 2 - Warm-up: predict, then run.

## Expected

### Variables

- a = 7 (typecasted to int)
- x = 5
- d = 5.0
- n = 130
- b = -126 (130 doesn't fit in byte, so it wraps around from -128 - 127)

### Expected Output

- 7 5.0 -126
- Two

## Actual Output

```txt
7 5.0 -126
Two
Three
```

# 3 - Complete the Product class.

### Checkpoint

Checkpoint: in a temporary main, create p1 = new Product("Tea", 10.5, 5) and p2 = new Product(p1), then set p2.name = "Coffee". p1 must still be Tea, and Product.totalProducts must be 2.

Class - TempMain

#### Output

- Tea
- 2

# 4 - Menu option 1: add a product.

### Checkpoint

Checkpoint: adding Samosa, 15, 20 works. Adding a product with price -5 prints the error, and it is not counted in Product.totalProducts.

#### Output

```txt
--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 1
Name: Samosa
Price: 15
Quantity: 20

--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 1
Name: Coffee
Price: -5
Quantity: 2
invalid price / quantity

--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 2
1. Samosa | Rs 15.0 | qty 20
```

# 5 - Menu options 2 and 3: display and total.

### Checkpoint

Checkpoint: with Samosa (15, 20) and Tea (10.5, 5), the total stock value is 352.5.

#### Output

```txt
--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 1
Name: Samosa
Price: 15
Quantity: 20

--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 1
Name: Tea
Price: 10.5
Quantity: 5

--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 3
Total stock value: 352.5
```

# 6 - Menu option 4: average price with casting.

### Checkpoint

Checkpoint: the same two products give 12.75 and 12.

#### Output

```txt
--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 1
Name: Samosa
Price: 15
Quantity: 20

--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 1
Name: Tea
Price: 10.5
Quantity: 5

--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 4
Average price: 12.75
Rounded Down price: 12.0
```

# 7 - Menu options 5 and 6: restock and duplicate.

### Checkpoint

Checkpoint: restocking Tea by 10 gives 15. Duplicating Samosa adds Samosa (copy). Exiting now prints Products created in total: 3.

#### Output

```txt
--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 1
Name: Samosa
Price: 15
Quantity: 20

--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 1
Name: Tea
Price: 10.5
Quantity: 5

--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 6
Product number: 1

--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 5
Product number: 2
Quantity to add: 10

--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 2
1. Samosa | Rs 15.0 | qty 20
2. Tea | Rs 10.5 | qty 15
3. Samosa (copy) | Rs 15.0 | qty 20

--- Campus Cafe Inventory ---
1. Add product
2. Display all products
3. Total stock value
4. Average price
5. Restock a product
6. Duplicate a product
0. Exit
Choose: 0
Goodbye!
Products created in total: 3
```

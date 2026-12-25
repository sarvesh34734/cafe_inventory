### What did you predict for Warmup.java, and what did it actually print? Explain the lines that surprised you.
I predicted the below output - 
- 7 5.0 -126
- Two

It printed - 
- 7 5.0 -126
- Two
- Three

What surprised me?
- Switch case printed Three because of no break statement

### What is the difference between the static variable totalProducts and the instance variable name?
A static variable like totalProducts belongs to the Product class itself, not to any object. There is only one copy, shared by all instances, and it can be accessed directly through the class (Product.totalProducts) without creating an instance.
An instance variable (name, price, quantity) belongs to each object. Every Product has its own separate copy, and it is accessed through an instance.

### What does the copy constructor do, and why does changing p2.name not change p1.name?
Copy constructor is used to copy attributes from object1 to other object. In our case from product p1 to p2. 
Since name is an instance variable, p1 and p2 have their own copies of it. Therefore, Changing p2.name doesn't impact p1.name.

### Why does Java force you to write (int) average when converting a double to an int, and what happens to the decimal part?
Double can store decimals and much larger values than int. So, by writing (int) we agree to potential data loss that might happen
when converting double -> int. The decimal part is truncated as the new value needs to fit into int specifications.
![finished website](https://github.com/vdemizki/broken-grid-design-with-CSS-grid/blob/master/images/broken-grid-example/finished-website-example.png)
### How can you create a website that follows Broken Grid's approaches using only css grid? Above you can see such a website which we want to implement step by step. 

### Step 1: Create a grid
Creating a grid means enclosing the contents of the website with lines. This creates a grid-like structure that can be seen at the bottom of the image. Once the grid has been created, it is good to number the individual lines from left to right and top to bottom, as this is important for the placement of the content later on. 

![make-grid-1](https://github.com/vdemizki/broken-grid-design-with-CSS-grid/blob/master/images/broken-grid-example/make-grid-1.png)

### Step 2: Define the distance between lines
The space that is defined can serve both for the content and for the individual distances between them. CSS grid layout uses the unit "fr" (fractional unit) for this. "1 fr" denotes part of the available space. For example, if you define it as "1fr 1fr 1fr" you get three parts that share the space equally. So each part gets 1/3 of the available space.
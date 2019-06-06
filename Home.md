### How can you create a website that follows Broken Grid's approaches using only css grid? Below you can see such a design of a website, which we want to implement step by step. 

![finished website](https://github.com/vdemizki/broken-grid-design-with-CSS-grid/blob/master/images/broken-grid-example/finished-website-example.png)

### Step 1: Create a grid
Creating a grid means enclosing the contents of the website with lines. This creates a grid-like structure that can be seen at the bottom of the image. Once the grid has been created, it is good to number the individual lines from left to right and top to bottom, as this is important for the placement of the content later on. 

![make-grid-1](https://github.com/vdemizki/broken-grid-design-with-CSS-grid/blob/master/images/broken-grid-example/make-grid-1.png)

### Step 2: Define the distance between lines
The space that is defined can serve both for the content and for the individual distances between them. CSS grid layout uses the unit "fr" (fractional unit) for this. "1 fr" denotes part of the available space. For example, if you define it as "1fr 1fr 1fr" you get three parts that share the space equally. So each part gets 1/3 of the available space. But how do you use this unit properly? The figure below reveals it. As you can see, it is smart to look for the smallest distance and define it as "1fr". This distance then serves as a fixed guide for all others. With websites that are asymmetrical, it can quickly happen that the smallest unit does not always fit completely into other distances. You can of course use comma numbers to make the design exact, but in our case it's not so important, which is why I sometimes rounded it up or down.

![make-grid-2](https://github.com/vdemizki/broken-grid-design-with-CSS-grid/blob/master/images/broken-grid-example/make-grid-2.png)

If the whole thing has been done for all distances, the result will look like this:

![make-grid-3](https://github.com/vdemizki/broken-grid-design-with-CSS-grid/blob/master/images/broken-grid-example/make-grid-3.png)

### Step 3: Implementation
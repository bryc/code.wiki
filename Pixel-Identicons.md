<!-- # Intro 

My pixicon project originally started as a pixellated representation of a 32-bit hash. Each raw bit of the hash controlled whether a pixel would be filled or not. Later it became a bit more advanced, but stayed pixellated. I eventually added triangles. In any case, it's time to go back to the drawing board and find a better way to generate memorable random patterns.

# Digging deep into symmetry 

GitHub's identicons aren't too dissimilar to mine, however mine uses more pixels, and I use an even number of them (thus the centerline is 'thicker'). But the world of embroidery and quilting gives new insights into symmetry. 
-->

# Four-fold radial symmetry

When working with identicons, "radial symmetry" typically means "4 corners use the same pattern in alternating 90-degree rotations". Which is technically four-order radial symmetry, whereas a mandela or snowflake would have more (think of Kaleidoscopes). 

However, sometimes things are.. different. Let's identify some edge cases here.

## Pattern 1: Four-fold

![image](https://user-images.githubusercontent.com/1408749/43811735-1939480e-9a8c-11e8-88ee-feacb644befd.png)

This is basic four-fold. A 6x5 pattern is repeated along each corner, rotating 90 degrees each time. The orange color is used to highlight 2-fold patterns, so simply imagine them all purple. There's only one 6x5 pattern being repeated here.

## Pattern 2: Two-fold

![image](https://user-images.githubusercontent.com/1408749/43811903-eed6ae02-9a8c-11e8-9906-d72a93e28f9b.png)

Here is a two-fold radial pattern. Two unique 6x5(?) patterns which are diagonally symmetrical.

However if you notice the center cross, it's completely symmetrical. That's not a mistake, I think. **It is possible that this is a separate 1x5 section** from the two 5x5 patterns. 

## Pattern 3: Two-fold (deceptive)

![image](https://user-images.githubusercontent.com/1408749/43810945-3e1a00cc-9a88-11e8-9a02-0d7de5856624.png)

This pattern is deceptive. At first glance it appears to be one 5x6 pattern repeating four-fold. But it is really two-fold utilizing very similar patterns:

![image](https://im3.ezgif.com/tmp/ezgif-3-3cc38c31b5.gif)

## Pattern 4: Four-fold (Unrotated)

![image](https://user-images.githubusercontent.com/1408749/43812871-59ef5744-9a91-11e8-98a5-4b4f289038bc.png)

This pattern does not rotate the four 5x5 corner pieces. But it does rotate the 1x5 cross pieces.

## Pattern 5: Things are getting complicated

![image](https://user-images.githubusercontent.com/1408749/43813634-8698a284-9a94-11e8-9082-34e9acfc739a.png)


This pattern seems to be a horizontal mirror, however it duplicates the 5x5 pattern at the bottom.
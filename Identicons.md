# What are Identicons? The History

In general, identicons are *unique and recognizable images that represent data*. They're nothing new, you've probably seen them in used as avatars in WordPress blogs, on GitHub and StackOverflow. And they're seeing usage in cryptocurrency as well.

The inspiration of the identicon has its roots in quilting, in the form of the 9-block pattern. Essentially, this boils down to symmetrical repeating geometric patterns. Humans have been using similar patterns for years, from the ancient Greeks to the Aztecs. It is perhaps innate in human nature to appreciate patterns. In fact, humans often see patterns where there are none, in a phenomenon known as [Pareidolia](https://en.wikipedia.org/wiki/Pareidolia). This is most often the case where a person recognizes human facial features in mundane things such as an outlet, or in the clouds. 

More examples: the Rorschach test is an interesting example where Pareidolia is combined with symmetry (a horizontal reflection of the ink blot). Kaleidoscopes and fractals are other examples of repeating patterns.

Exploiting the way humans perceive patterns seems to be key to creating these types of identifiable icons. But the problem is doing so algorithmically and in such a way that a large number of unique icons are possible. Typical identicons appear to have terrible collision statistics, and in reality are only useful for **differentiating small numbers of information at a time**. Raw hash digests such as `63a8fb2aec6f5a1`  can have significantly more possible values than the images used to represent them. My goal is to **reduce this limitation as much as possible without sacrificing visual clarity**.

The rest of this article will focus on analyzing the structure and mathematical possibilities of the 9-block pattern, including derivative designs.

# Analysis
Don Park is largely credited with [inventing the identicon](http://web.archive.org/web/20070206213620/http://www.docuverse.com/blog/donpark/2007/01/18/visual-security-9-block-ip-identification) in January 2007 when he added icons to user comments on his blog. Based on an [earlier concept he had for avoiding phish attacks (2004)](http://web.archive.org/web/20070208033427/http://www.docuverse.com:80/blog/donpark/2004/05/03/secure-ui-9-block-phishmarks), called "phishmarks", it displayed a unique icon based on a user's IP address next to the comment. This in effect allowed viewers to identify comments by the same user. Don Park was in fact heavily inspired by [Nine Block](http://www.levitated.net/daily/lev9block.html), a 9x9 pattern generator made in 2002 by Jared Tarbell.

With that out of the way, here is a simplification of the classic identicon, designed by hand:

![image](https://user-images.githubusercontent.com/1408749/43691786-2793807a-98ef-11e8-8dbe-f27bf2ee6f05.png)

It is composed of two types of triangles and a diamond. A blank square and a filled square could be considered other possible shapes, making a total of 5 shapes. There are only 3 unique shapes that are repeated. If you ignore starting orientation, this means only 125 possible patterns (5<sup>3</sup>). If you consider all rotations of the non-symmetric triangles, the total is 11, making 1,331 possible patterns (11<sup>3</sup>). If we limit the center to only symmetrical shapes, it is instead 363 possible patterns (11×11×3). With color, there are more possibilities, however the same 363 base patterns would be constantly reused. This, I think is the main flaw of identicons.

### Nine Block (2002)

To confirm this, let's look at **Nine Block**, the original inspiration for identicons:

![image](https://user-images.githubusercontent.com/1408749/43690338-68fa5610-98d6-11e8-879b-3c46000a58cf.png)

Jared defined 16 base shapes to be used in total. 4 are symmetrical, and 12 have 4 alternate orientations. The center can only use the 4 symmetrical shapes. This means there are actually 52 possible shapes, allowing for 10,816 unique patterns (52×52×4).  A big improvement from my example.

However Jared's actual implementation (in the screenshot) has only 34 possible shapes (2+8×4). So the screenshot example has only 2,312 unique patterns (34×34×2). If you look closely, you'll even see **repeated patterns**. See the following list of shapes:

![image](https://user-images.githubusercontent.com/1408749/43693294-18dd2fca-98fb-11e8-93c7-e58fe3cd8b59.png)

The flash implementation only uses 10 shapes, and one of them doesn't even exist Jared's original 16 shapes.

### Jdenticon

Let's now look at jdenticon briefly, a modern variation of the design:

![image](https://user-images.githubusercontent.com/1408749/43693584-c34dd530-98fc-11e8-9d3f-e3e6eedabcde.png)

While this one is 4x4 instead of 3x3, the principle is the same, there are only 3 unique shapes on screen. But this time, there are 14 unique center shapes, and only 10 corner and side shapes (2+2×4). This results in a total of 1,400 unique patterns (10×10×14). Again we are ignoring color.

Theoretically, if we combine the 14 center shapes with the 52 shapes of Jared's code, there is potentially 37,856 patterns. 

### Don Park (2004, 2007)

Time for Don Park's contribution. Starting with the stuff from 2004, sadly limited with info:

![image](https://user-images.githubusercontent.com/1408749/43699111-64abc8c4-991b-11e8-901a-a7172544297d.png)

According to Don Park's technical info, there are 3 bits for the center piece and 7 bits each for the corner and side shape. That would seem to indicate 8 center shapes and 127 shapes for the other two. That would indicate 129,032 unique patterns (127×127×8). Seems promising, sure. But the lack of documentation prevents me from understanding the implementation.

What I can verify is that all but one of Jared's 16-shape set is present in the above example. It also uses a new development: Inverted shapes. Essentially a new shape is created from the negative space of the original shape, and the original shape becomes negative space.  This technique may have a caveat that produces duplicate shapes. But more on that later.

I've counted 6 shapes for center pieces. Indeed, it takes 3 bits to store the number 6. I've also counted 11 symmetric shapes. and 4 non-symmetric shapes. 15 in total. The 11 symmetric shapes have inversions. And 2 of the non-symmetric have inversions.

So (1 + 1 + 1×2 + 1×2) + (11×2) × 4 = 94. It just so happens that 94 also requires 7 bits. Based on this, we can estimate that there are 53,016 possible unique patterns (94×94×6) in Don Park's 2004 implementation.

The 2007 implementation is unchanged for the most part.

![image](https://user-images.githubusercontent.com/1408749/43707276-b14a8e80-9935-11e8-8df1-471fef4fa405.png)

But we now know what happened to the missing shape:

![image](https://user-images.githubusercontent.com/1408749/43703742-c4bde50c-992b-11e8-893d-8aab69b781a1.png)

Patch 4 is no longer a rectangle, but a 'bowtie'. And patch 12's initial state changed position. Aside from that, it is identical to Jared's code. The use of inversions is a good idea, but it is poorly executed. For example, Patch 2 rotated 180 degrees and inverted is equal to Patch 2 rotated 0 degrees. This may not be the only example.

What needs to be done is each patch needs to have defined properties instead of every one being able to be inverted and flipped, etc. And a master list needs to be generated based on the properties (e.g. shape can be inverted, shape can be rotated, etc.). This would eliminate the possibility of collisions due to symmetry issues.

{INSERT FINAL CALCULATION HERE}


### WP_Identicon (2007/2008)

This is WP_Identicon, a WordPress plugin used by Gravatar and StackOverflow:

![image](https://user-images.githubusercontent.com/1408749/43706772-47a336d6-9934-11e8-827d-20c9636dee7a.png)

It actually has **a lot** of shapes. And it uses inversions as well. It is 4x4 and uses only 1 color.

Here is a list of the shapes:

![image](https://user-images.githubusercontent.com/1408749/43706001-26b93166-9932-11e8-9317-d02838be91d1.png)

There is also an alternate list of shapes floating around without an empty square:

![image](https://user-images.githubusercontent.com/1408749/43708496-8eba7e0e-9938-11e8-87d9-9cb582ca0f2f.png)

### Others...


This is visiglyph:

![image](https://user-images.githubusercontent.com/1408749/43704882-0b9a9ec2-992f-11e8-9f5c-3c9ad1cd3867.png)

No code available. But has circles, diamonds and double triangles. Same general structure. Doesn't seem to use inversions.

This is "PHP Identicon":

![image](https://user-images.githubusercontent.com/1408749/43708249-0b2ddf0e-9938-11e8-8bd8-9ef09e876dee.png)

Based on Don Park's code. Originally posted on [SourceForge](https://identicons.sourceforge.io/) in 2009. [A port to JS](https://github.com/FrancisShanahan/Identicon5), [Original PHP implementation](https://pastebin.com/uS93dD9Q).


This is "qidenticon.py" or "identicon.py":

![image](https://github.com/user-attachments/assets/86ed64dc-fbb2-4dfc-a6c7-7aa7c2a8509a)

This is very similar to the previous, posted to [GitHub](https://github.com/shnjp/identicon/blob/master/identicon.py) in 2010 (2009?). qidenticon was based on it and made in 2013.

https://github.com/shnjp/identicon/blob/master/identicon.py
https://github.com/Bitmessage/PyBitmessage/blob/master/src/qidenticon.py

Sample image is specifically taken from: https://github.com/jakobvarmose/go-qidenticon. There's also a slightly modified fork: https://github.com/fivenp/go-identicon.


****
















<!-- 
### My contributions

Now for something completely different. Pixel buffers. This is what GitHub's identicons look like (I added the lines of symmetry):

![image](https://user-images.githubusercontent.com/1408749/44133579-6e614ac8-a02e-11e8-87d1-e325be324ddb.png)

They are very simple. With a 3x5 grid, there are 32,768 (2<sup>15</sup>) possible base patterns. Then a color is specified. It's hard to say how many unique colors there are, since human vision can vary. But the color variations bring us at least 1 billion different icons. 

The ideal approach would be to combine the two methods, as each has their own flaws.

**Here is the initial version of pixicon.js, my pixel-based identicon generator:**

![image](https://user-images.githubusercontent.com/1408749/44133984-a1825b34-a030-11e8-99f5-f04b807b2083.png)

In this version, which can be implemented in 6-15 lines, 32 random pixels are generated on an 8x4 grid (either *on* or *off*). That is already a healthy 4 billion possible patterns. We then reverse the pixel array, which flips the image on both x and y axis. Then two random colors are assigned to each half. And there are two possible orientations (90 degree rotation). This results in a large number of possible icons. Mathematically, there are `2**32 * (360*60*40) * (360*60*40) * 2` possible icons, about 6.4 sextillion.

But one flaw is that the patterns aren't sufficiently memorable. GitHub's identicons work well because there are fewer pixels to remember and each one is large. GitHub also uses horizontal-only reflection which seems to trick our brains better at seeing patterns. 

Switching to horizontal-only makes them slightly more memorable:

![image](https://user-images.githubusercontent.com/1408749/44134885-ad034b72-a034-11e8-8742-47a88f43242e.png)

This is also the general design behind [blockies](https://github.com/download13/blockies) (used by Ethereum):

![image](https://user-images.githubusercontent.com/1408749/44135047-4e84ea8c-a035-11e8-95d2-c5494629a313.png)

And as a bonus, a more recent take of my own (I call them pixibuds):

![image](https://user-images.githubusercontent.com/1408749/44201988-b43d3f80-a118-11e8-8025-80d2c59a7c2e.png)

The main difference is that there are two layers of random pixels, one covering the other, each with their own unique color. The reflection shares the same colors, but the contrast is slightly adjusted to make it a bit shiny.

****

**Moving forward**, I tried to add triangles to the original design:

![image](https://user-images.githubusercontent.com/1408749/43694665-6f0ff808-9902-11e8-9d6d-90b0602ce351.png)


The basic principle is the same, but triangles are added. I also combine symmetry and rotation modes. Adding triangles means 6 possible shapes, not just 2. This allows for 6<sup>32</sup> **base patterns**. Which is a REALLY large number, we're talking 7958661109946400884391936 here (7 septillion). And this does not take color into account at all, or the rotation/reflection modes.

But again, a lot of these aren't that memorable, lack distinct patterns and appear more like white noise. But for the most part, they are highly differentiable from each other, and are highly variable. There is potential here.

**Update: New version with radial and diagonal symmetry**:

![image](https://user-images.githubusercontent.com/1408749/44133275-fd8ba970-a02c-11e8-9883-217b5187110d.png)

These should hopefully be a big improvement over the previous versions. It now uses radial symmetry as well as diagonal symmetry. I'm not quite sure how many possible icons there are. Depending on the mode, there can be 32 thousand to 521 octillion (huge) base patterns. But these patterns typically look better due to symmetry. 

One of the key improvements here is that colors are no longer split into halves. Instead, the icon is generated in two passes. One layer of pixels in one color, and another in a second color. This allows for some pleasant color variety. Also, there are 2 different shades of each color (altered darkness/lightness), giving a bit more life to the icon.

A good thing about using triangles is that they can overlap and sometimes make other shapes:

![image](https://user-images.githubusercontent.com/1408749/44136192-d4592106-a039-11e8-9ecb-df2634fe003e.png)

However I'm wondering if it's too "busy", or too many pixels. It's a 11x11 grid, and the triangles can sometimes be hard to see at smaller resolutions. I also am on the fence on whether **pixels work better**:

![image](https://user-images.githubusercontent.com/1408749/44135563-9091eb44-a037-11e8-8593-3d260853a48d.png)
_Icons are the same color/pattern, but displayed in pixel (left) and triangle (right) mode._

**Ideas to improve design**:
1. Use 9x9 and 8x8 grids (4x4 blocks), which should look better at low res (32x32).
2. Stop using 'random' patterns which can sometimes end up bland. Use **forced symmetry modes**, and perhaps probability maps (likelihood that a square will be filled by a certain shape). And perhaps even shape relationships.
3. Use a better color algorithm to generate distinct and compatible colors. There are some interesting solutions available.
4. Use a wider variety of shapes, which play well on a 4x4 pixel grid.

A proposed list of 4x4 shapes (vectorized, ideally):

![image](https://user-images.githubusercontent.com/1408749/44143129-74582c36-a050-11e8-89b6-156b64e6dc68.png)

Note: Some of these shapes are too small at 32x32. 


Note: Layering is indeed the key to creating interesting patterns. Here is a quick hack of Don Park's code that shows before/after:

![image](https://user-images.githubusercontent.com/1408749/44243758-d083bf80-a19e-11e8-9cc9-40dcd26ef704.png)

It's not ideal (doesn't work with transparent backgrounds), but it shows yet another example of the added complexity of layering.

****


# Inspiration from *actual* quilt patterns

Perhaps we can learn a bit more from actual quilting patterns to accomplish our goal.

![image](https://user-images.githubusercontent.com/1408749/43691631-3f790856-98ed-11e8-8683-b783d3d91406.png)

Hmm, some of these patterns don't conform to the 9-block pattern:

![image](https://media.giphy.com/media/39jQB4ZVRvObbQQvMF/giphy.gif)

6, 7, 9, A, F and H are incompatible and follow a different pattern. Maybe these alternate patterns can be used as separate modes?

# Inspiration from stitchwork

While quilting deals with a lot with geometric shapes, stitching appears more like pixels in a grid.

Inspired by hungarian stitching, Martin Schneider came up with this identicon scheme in 2012:

![image](https://user-images.githubusercontent.com/1408749/64232695-71374100-cec0-11e9-8a87-e451e84787d5.png)

It's quite simple. A 5x4 grid is rotated around the canvas, leaving a centerpiece. Each corner contains the same pattern, simply rotated. However, the way the pattern is generated here might indicate further symmetry on the diagonal axis.

Another example ([Invaders](http://www.algorithmic-worlds.net/info/info.php?page=pg-invaders)) has a 5x3 grid but a 2x2 centerpiece:

![image](https://user-images.githubusercontent.com/1408749/64233706-cbd19c80-cec2-11e9-88cc-385308fbe765.png)

Again, it is a simple random pattern repeating, rotated 90 degrees each time.

<!-- #### honestly dont know why these comments are all the way here #### -->

<!-- For example, your e-mail address could be represented as 

A guy called Don Park "invented" the identicon in 2007, but to say that would be unfair to his inspiration.

In January 2007 Don Park coined the term identicon. Originally designed t soon spread like wildfire and many variants were quickly created. -->

<!-- Jared Tarbell was inspired by -->

<!-- a flash-based pattern generator called Nine Block made in 2002. In fact, he also made a 5x5 "space invaders" icon generator before GitHub even did it. -->

-->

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

What I can verify is that all but one of Jared's 16-shape set is present in the example. It uses a new development: Inverted shapes. Essentially a new shape is created from the negative space of the original shape, and the original shape becomes negative space.  This technique may have a caveat that produces duplicate shapes. But more on that later.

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

Have basically no info on this one. Even the screenshot might be inaccurate. [A port to JS](http://francisshanahan.com/index.php/identicon5/).

****

### My contributions

Now for something completely different. My identicon design prototype:

![image](https://user-images.githubusercontent.com/1408749/43694665-6f0ff808-9902-11e8-9d6d-90b0602ce351.png)


First of all, there's no radial symmetry here (however, it *can* be done; I'll do it later). Instead of generating 3 distinct shapes, there are 32 distinct blocks that can be one of 6 shapes, generated at random. That pixel matrix is then reflected (like a Rorschach inkblot) on the x or x+y axis. This design allows for 6<sup>32</sup> unique base patterns. Which is a REALLY large number, we're talking 7958661109946400884391936 here (7 septillion). And this does not take color into account at all, or the rotation/reflection modes.

One problem is the that some icons look less like a pattern and more like white noise. But for the most part, they are highly differentiable from each other, and are highly variable. There is potential here.



# Inspiration from *actual* quilt patterns

Perhaps we can learn a bit more from actual quilting patterns to accomplish our goal.

![image](https://user-images.githubusercontent.com/1408749/43691631-3f790856-98ed-11e8-8683-b783d3d91406.png)

Hmm, some of these patterns don't conform to the 9-block pattern:

![image](https://media.giphy.com/media/39jQB4ZVRvObbQQvMF/giphy.gif)

6, 7, 9, A, F and H are incompatible and follow a different pattern. Maybe these alternate patterns can be used as separate modes?

<!-- For example, your e-mail address could be represented as 

A guy called Don Park "invented" the identicon in 2007, but to say that would be unfair to his inspiration.

In January 2007 Don Park coined the term identicon. Originally designed t soon spread like wildfire and many variants were quickly created. -->

<!-- Jared Tarbell was inspired by -->

<!-- a flash-based pattern generator called Nine Block made in 2002. In fact, he also made a 5x5 "space invaders" icon generator before GitHub even did it. -->


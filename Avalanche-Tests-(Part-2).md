Okay then, now I'm focusing on various iterations of simple hash functions I've been experimenting with, to show how a hash function design might evolve.

# cyb0
![image](https://user-images.githubusercontent.com/1408749/232122195-24111f7a-fb32-4a73-8add-ded12b8c38a9.png)
```js
function cyb0(key, h = 1) {
    for(let i = 0; i < key.length; i++) {
        h += h << 1;
	h += key[i];
    }
    return h >>> 0;
}
```

So, this is our base function. It's a terrible hash, but it introduces us to important concepts:

* We initialize the hash to a non-zero value, so any zeroes in the input still change the output.
* We _add_ a left shifted version of the hash back into the hash. This establishes position-dependence and serves as a minimal mixer. Adding or XORing a transformed version of the hash, back into the hash, is a common approach for achieving mixing, and is often extended to multiplication as well.


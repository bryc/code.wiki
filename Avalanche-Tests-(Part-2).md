For this part, I'll be focusing on various iterations of simple hash functions that I've been experimenting with. This shows how a hash function design might evolve.

# Cyb 0a
![image](https://user-images.githubusercontent.com/1408749/232122195-24111f7a-fb32-4a73-8add-ded12b8c38a9.png)
```js
function cyb0a(key, h = 1) {
    for(let i = 0; i < key.length; i++) {
        h += h << 1;
        h += key[i];
    }
    return h >>> 0;
}
```

This is our base function, a bare minimum hash. It's a terrible hash, but it introduces us to important concepts:

* We initialize the hash to a non-zero value, so any zeroes in the input still change the output.
* We _add_ a left shifted version of the hash back into the hash. This establishes position-dependence and serves as a minimal mixing operation. Adding or XORing a transformed version of the hash, back into the hash, is a common approach for achieving mixing, and is often extended to multiplication as well.

# Cyb 0b
![image](https://user-images.githubusercontent.com/1408749/232124887-609087de-bb04-4b24-a164-8b42cc981307.png)

```js
function cyb0b(key, h = 1) {
    for(let i = 0; i < key.length; i++) {
        h += key[i];
        h += h << 1;
    }
    return h >>> 0;
}
```

With a simple change of the operation order, we achieve a very slight improvement. Generally, we want to incorporate our input as early as possible, so that  dispersive operations have more entropy to work with.


# Cyb 0c
![image](https://user-images.githubusercontent.com/1408749/232128052-a324765d-824a-4f7e-88b4-4298636772d1.png)


```js
function cyb0c(key, h = 1) {
    for(let i = 0; i < key.length; i++) {
        h ^= key[i];
        h += h << 1;
    }
    return h >>> 0;
}
```

XORing the input byte here instead of adding has an interesting effect. In some cases I've found that it reduces collisions. Though in this particular case, it's not a significant improvement.

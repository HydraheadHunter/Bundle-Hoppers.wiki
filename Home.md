This is a small project that for once I don't expect to balloon out of initial scope. Is, and will hopefully continue to be, one page wiki.

# Features
## Hoppers Insert into Bundles
A hopper pushing items into a decorated pot that is filled with a bundle will push items into the bundle.

### Strict Insert Mode
If the decorated pot being inserted into is made of 3 or more Sherds (not bricks), the hopper will only insert into the bundle items that the bundle already contains. That is, if a bundle has two of each of the wool blocks, any wool block that goes through the hopper will be able to be pushed into the bundle, but no non-wool blocks will be.

## Hoppers extract from Bundles
A hopper extracting items from a decorated pot that has a bundle in it will extract items from the bundle first. Items will be extracted, as able, taking one item at a time from the largest stack inside the bundle. Once the bundle is empty, the bundle will be extracted from the decorated pot too.

## Comparators Read Bundle Fullness
A comparator reading from a decorated pot which contains a bundle will, instead of constantly outputting 15, output a reading based on the bundle's fullness: It will always output a minimum reading of 1.

## Dispensers Can Place Decorated Pots.
This might seem like an odd inclusion, but if you wanted to fill a bundle by hopper, while hoppers can extract items from a bundle, the only way to get the bundle out of the pot while still full of items is to break the pot. Meaning that fully automating the bundle filling process requires being able to automatically replace the decorated pot.

# Planned Features
## Manually remove a bundle from a decorated pot
I figure you should be able to manually remove a bundle from a decorated pot without needing to destroy the pot. Just click (or maybe shift-click) pot with empty hand and get Bundle. I'll be looking into how I can make this happen for a later release.

## Decorated Pots+Bundle models
Currently there is no visual distinction between an empty decorated pot, and a decorated pot with a bundle in it. I'd like to add models for all 17 flavors of bundle. I'm not familiar enough with rendering engine and what-not to make it happen for the v0.1.0 release, and will be looking to familiarize myself with the engine enough to make it happen in a later release.

# Not Planned Features.
I ain't giving the decorated pots a UI. Dats too much work and kinda defeats the point of em if you ask me. If y'all wanna go at it, have fun.

# Videos

There are two videos demonstrating features for this mod: one demonstrating [basic inserting, extracting, comparator reading, and automatic pot placement](https://youtu.be/X2xzgN1UHSg) features, and a second demonstrating [the strict insert](https://youtu.be/_naW0y8hD-0) feature.
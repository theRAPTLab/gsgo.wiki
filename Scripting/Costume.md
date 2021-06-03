**COSTUME FEATURE CONTENTS**

[[_TOC_]]

---

# `flipX` and `flipY` property

Flip the sprite texture either along the x-axis or y-axis during Physics updates.

## Syntax
`featProp Costume flipX setTo <boolean>`
where `<boolean>` is `true` or `false`.

Flipping is implemented by PIXIjs via a negative scale setting.  Setting this property to true will tell the Physics feature to use a negative scale when sizing the sprite.

Currently most Costume updates are handled by other Features, so setting this property will have no immediate effect.  We need to rewrite Costume do its own phase loop processing in order to do that.

## To Use
1. Make sure Physics feature is enabled.
2. Set the property 


# `setColorize`

## Syntax
`featCall Costume setColorize <red> <green> <blue>`

where `<red>`, `<green>`, and `<blue>` are values between 0 and 1.

This will apply both a ColorOverlay at 50% alpha, and an AdjustmentFilter to the sprite.

# `resetColorize`

## Syntax
`featCall Costume resetColorize`

This will remove the color overlay and adjustment filters and restore the sprite to its original colors.

# `randomizeColor`

# Syntax
`featCall Costume randomizeColor <red> <green> <blue>`

This will **change** the **existing** colorized color of the sprite by a random +/- <red> <green> <blue> amount.  The color values allow you to control how much the color should deviate from the original color.

For example, if you have a green sprite, and you want to randomize ONLY the green levels, you could call:
```
featCall Costume randomizeColor 0 1 0
```
With this call green might be changed by as much as 1.0.  But red and blue would never be changed.

On the other hand, if you have a green sprite, and want only small changes in red and blue, you could call:
```
featCall Costume randomizeColor 0.2 0 0.2
```
With this call green will never be changed, but red and blue might vary by as much as 0.2 in either direction.  e.g. if the sprite's red color was originally 0.5, the 0.2 randomization value might set it to as low as 0.3 and as high as 0.7.

You'll have to play with the values to determine what works best for a given sprite image.


# How to Use It

The colorize methods are all part of the Costume Feature.

Example:
```
# PROGRAM DEFINE
useFeature Costume
featCall Costume setCostume 'bee.json' 0
// Turn the bee green
featCall Costume setColorize 0 1 0
# PROGRAM UPDATE
when Moth touches Tree [[
  // when moth touches tree show the true colors
  featCall Costume resetColorize
]]
when Moth touches Mushroom [[
  // when moth touches Mushroom show psychedelic color changes
  featCall Costume randomizeColor 1 1 1
]]
```

See !97
# Backgrounds

Drop your own wide landscape photos here (JPG, PNG or WebP, ideally 1600px or wider),
then add them to the `SCENES` list near the bottom of `../index.html`:

```js
mine: { label: 'My view', src: 'backgrounds/mine.jpg', pos: .5, blur: 1.2, dim: .05 },
```

- `pos`: where to crop vertically (0 = top, 1 = bottom)
- `blur`: softness, to look like it's behind wet glass
- `dim`: darken a bright photo a little (0 to .2)

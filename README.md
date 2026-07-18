# Instagram Carousel Pixel Calculator

A practical reference for planning one master canvas before splitting it into seamless Instagram carousel slides.

## Quick formula

```js
const slideWidth = 1080;
const slides = 5;
const masterWidth = slideWidth * slides; // 5400 px
const portraitHeight = 1350;
```

| Slides | Master width | Portrait height |
| ---: | ---: | ---: |
| 3 | 3240 px | 1350 px |
| 5 | 5400 px | 1350 px |
| 7 | 7560 px | 1350 px |
| 10 | 10800 px | 1350 px |

## Workflow

1. Choose the number of slides.
2. Design one continuous master canvas.
3. Keep important text away from every 1080 px cut line.
4. Export as PNG or high-quality JPEG.
5. Split left-to-right and keep filenames numbered.

For browser-only splitting and numbered downloads, use [Image Splitter Online](https://www.image-splitter.com/?utm_source=github&utm_medium=referral&utm_campaign=backlink_image-splitter-online). Images are processed locally in the browser.

## Notes

- Instagram portrait slides use a 4:5 ratio: 1080 × 1350 px.
- Square slides use 1080 × 1080 px.
- Test swipe order before publishing.
- Never resize individual slices after splitting; that can create visible seams.

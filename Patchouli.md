I use Patchouli for my in-game guide book. You can find them here: https://github.com/VazkiiMods/Patchouli

Patchouli is a fantastic library and stupidly useful for any kind of mod. But, it does have some failings and limitations that can be disheartening. I was able to find a way through nearly all my blockers, and this is how.

# "Custom Fonts"
### The Problem
By default, Patchouli uses the Minecraft unicode font. It's baked into Minecraft and is solid for readability, but it can look weird at different resolutions because Patchouli upscales the rendering of the text. The upscaling can result in some letters looking thicker than others, and generally messy.

I not only wanted to find a way to bypass this issue, but I also had another problematic requirement. I wanted to display some entries in symbols initially, and then flip them to English once an advancement was unlocked.

While Patchouli template components can be configured to display or hide depending on what advancements the player has, supporting a second custom font alongside Minecraft unicode was simply out of the question. All answers I found online and within the Patchouli community pointed towards flat out replacing the Minecraft unicode font... which wouldn't solve my issue.

### "Text" on The Page
My solution completely bypasses the concept of 'text' entirely within the Patchouli framework. Instead of rendering text, I render an image in a custom template precisely sized and positioned. With transparency in the image, I am able to fake text in whatever font I wish. Because it's an image, I can also do anything I want to it... including scribbles, scratches, and custom placed symbols.

In order to pull this off, I needed to figure out what the precise dimensions were for an image being embedded into a Patchouli book so I could make a template for my 'text'. I made a custom testing template that rendered a blank, solid orange image. From there I adjusted its positioning, width, and height until it covered the desired area.

Via all this experimentation, I worked out the following custom template. It renders a normal Patchouli header and the image below it such that the image covers the entire area that text would be.

```json
{
  "components": [
    {
      "type": "patchouli:header",
      "text": "#header_text#",
      "x": -1,
      "y": -1
    },
    {
      "type": "patchouli:separator",
      "x": -1,
      "y": -1
    },
    {
      "type": "patchouli:image",
      "image": "#image_path#",
      "width": 116,
      "height": 116,
      "y": 20,
      "texture_width": 116,
      "texture_height": 116
    }
  ]
}
```

116 was the magic number for display. From there I created a testing image with content. The important bit was that the aspect ratio of the image matched that of the dimensions I was rendering in Patchouli. In this case, it was a square 1:1 ratio (166x166 pixels), so the images I use with this template are squares.

By setting the width, height, texture_width, and texture_height as I have done... I could use any dimension square image. Now the trick was to find what dimensions for the image lined up with what was in-game.

## Figuring out the Image Dimensions

My method for figuring out the dimensions was very... primitive. I literally just screenshotted Minecraft and loaded it into Paint.net and determined how many pixels were being used in the designated image area.

My first attempt came up with an image of 220x200 pixels. But, after adding content I found that Patchouli actually has 2 rendering sizes depending on the client's screen size. We'll call them the large and small rendering sizes.

The small size is what I had worked with. And when my Patchouli interface was in that small size rendering mode, it looked perfect. But when I increased the window size the image was scaled up to match the new large rendering size. This caused my font to look just as wacky as the Minecraft unicode font... which was unacceptable.

So instead, I scaled my image to properly fit the large rendering size at a solid 348x348 pixels. It looked perfect at the large rendering size and, as expected, retained the artifacting problem at the smaller size. But it was still legible. Given that nowadays most monitors can support a resolution large enough for the large rendering size, I opted to stick with cleanly supporting the large size instead of the small.

Once I had my final image dimensions, it was just a matter of making a template, finding fonts I liked, and making the images for each page I needed.
I cannot sing enough praises about GeckoLib and their team. They were one of the few communities I found helpful and insightful. They explained new features, helped me with bugs, and were polite all the way through. Specifically, Tslat was awesome. 10/10

# The Tomes
The Tomes models and animations were very fun to figure out, but they involve some black magic.

### The Tome Models
The Tome models themselves are normal GeckoLib animated items. At the time of writing this GeckoLib is on version 4, so they implement GeoItem. Every Tome item shares the same animation JSON file, but the model geo.json file and the texture is dynamically selected based on the Tome.

I named all my Tome-related resource files in a way such that I could use the Tome's registered Identifier path to reference the file name. For instace, the `epitome:fire_tome` item has resource files named `fire_tome.??` so I could use the Identifier path to construct the file names. You can see all of this in the TomeModel.java (TODO LINK).

Because every Tome has the same general shape and positioning, the animations file can be shared.

# The Page Flipping
### Two Models
The page flipping animation has two parts to it. The first is in the Tome model. Every Tome has like 3-4 page bones that flip left or right depending on what animation you play. But the page that displays the currently selected spell is NOT a part of the Tome model itself.

The spell pages are their own Spell Page model. They have also been configured to use the same animation file the Tome model does. I did this by making a placeholder 'spell page' bone inside the Tome model and making the animation for it there. Once that was saved, I imported it into the Spell Page model.

The Spell Page model has the same positioning and display settings as the Tome model. So the animations I make in the Tome model transfer over perfectly to the Spell Page model. The various instructions for bones that don't exist are just ignored, so it doesn't matter that they are there.

Overall, this let me take a single page with specifically synced animations out of the Tome and into its own model. Because it's in its own Spell Page model, I can dynamically select its texture. I did the same thing with the spell Identifiers and spell page texture names as I did with the Tomes.

From there, I just needed to get the Spell Page model to render in-game on top of the Tome model.

### Rendering the Spell Page Model
In order to render the Spell Page model on top of the Tome model in the exact same position, I used a GeoRenderLayer such that `public class SpellPageLayer extends GeoRenderLayer<TomeItem>`. Layers are pretty much what they sound like. They are a layer on top of an existing model that we can do whatever we want with.

In order to pull this off I needed to create the layer in `SpellPageLayer.java`, the model in`SpellPageModel.java`, the layer's renderer in `SpellPageLayerRenderer.java`, and an Animatable in `SpellPageAnimatable.java` (TODO LINKS).

The piece of note here is the Animatable. GeckoLib animated models are all linked to an Animatable. Animation controllers are part of the Animatable. When you trigger an animation, it will proliferate to any model associated with the given Animatable. This means that if we attempted to connect the SpellPageLayer to the TomeItem animatable, then any animations we play on the Tome would get automatically played on the layer as well.

While this may sound convenient, in my use case it was not wanted. I needed explicit control over the Spell Page modal. So, I created the SpellPageAnimatable which is a basic class that purely serves as an Animatable for the layer. The SpellPageAnimatable lives on the TomeItem, which lets me pass information from the TomeItem down the chain to the SpellPageModel, which is where I needed to dynamically set the texture.

At the end of it all, we get the page flipping animation with the dynamic texture that displays what spell you have selected.
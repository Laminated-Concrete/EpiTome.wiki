When creating the Rituals framework, I wanted a better way of defining Rituals that didn't require wacky hardcoded shenanigans. I wanted to use JSON. But, in order to use a JSON file I needed to load it as a resource.

Adding your own custom resource is not hard, but not well documented. As of writing this, the Fabric wiki post about custom resources was ultimately useless. After searching and searching for days, I finally came across a post in the Fabric discord server from forever ago that had what I needed.

## When Resources Load
The first thing that confused me what when in my code I could load resources. Originally, my instinct was to just go get the JSON file when the Ritual was executed. But, I learned my first major point a short while after.
1. Resources are loaded when the game loads into a world.

This means that unless you whip out some wacky fragile black magic, you need to load all your data in on load. Or more specifically, in your mod's `onInitialize()` method in the class that `implements ModInitializer`.

Because of this, you need to store your data once it has been loaded. In my case, I store my data in an instance of the RitualManager class. But... there is a catch here. Because we are handling our own data, we need to make sure that we avoid memory leaks. So we need to wipe any existing data that was around before the resource loaded, and then add the new data. The Fabric wiki touches on this idea and recommends using a try-with-resources thing and a stream... which was confusing as all hell and just didn't work.

## Reading JSON
In my use case, I needed to read JSON files. Thanks to that Discord conversation I mentioned, I knew that there was some built in JSON handling functionality. If you need to read files of a different type, this part will probably differ for you.

I used the `JsonDataLoader.load()` method to read my data, passing it the `ResourceManager`, the folder name, a GSON object, and a HashMap for the results. From there, I iterate over the HashMap and store the ritual information in the `RitualManager` as previously mentioned.

## A Code Walkthrough
All in all, here is the current functioning code sample straight from EpiTomeMod.java (TODO LINK).

```java
// This sets up our custom resource path and whatnot. Final path is "resources/data/epitome/rituals/file-name.json"
ResourceManagerHelper.get(ResourceType.SERVER_DATA).registerReloadListener(new SimpleSynchronousResourceReloadListener() {
	@Override
	public Identifier getFabricId() {
		return new Identifier(MOD_ID, "epitome_resources");
	}

	@Override
	public void reload(ResourceManager manager) {
		Map<Identifier, JsonElement> results = new HashMap<>();
		// we use the JsonDataLoader because it already has everything we need
		JsonDataLoader.load(manager, "rituals", new Gson(), results); // the 'dataType' param here is actually the target folder name
		LOGGER.info("Trying to reload json DATA = " + results.entrySet());
		// the loaded data is placed in the results object, so we iterate over that
		for (Map.Entry<Identifier, JsonElement> entry : results.entrySet()) {
			// From here we pass the entry data directly over to our ritual structure register logic
			ritualManager.parseRitual(entry.getKey(), entry.getValue());
		}
	}
});
```

Now, lets go line by line.

***

```java
ResourceManagerHelper.get(ResourceType.SERVER_DATA).registerReloadListener(new SimpleSynchronousResourceReloadListener() {
	...
});
```

This guy looks complicated, and sort of is. `ResourceManagerHelper.get(ResourceType.SERVER_DATA)` gets us the `ResourceManagerHelper` for the target `ResourceType`. `SERVER_DATA` means that we are going to get the `data` resource helper... as in the `/resources/data/epitome/` location. If we were to pass `ResourceType.CLIENT_RESOURCES` instead, we would get the `/resources/assets/epitome/` location.

From there, we use `registerReloadListener()` to register a new reload listener. This means we are registering a handler that will run when resources are reloaded... which happens on world load or when you use the `/reload` command in-game.

We pass a `new SimpleSynchronousResourceReloadListener()` into `registerReloadListener()`. `SimpleSynchronousResourceReloadListener` is a Fabric API thing and is the most simplistic form of a reload listener we have available as of writing this. I wanted simplicity. No fancy things. You'll note that we are creating a `new` one of these and thus need to define some stuff.

***

```java
@Override
public Identifier getFabricId() {
	return new Identifier(MOD_ID, "epitome_resources");
}
```

This method override is very simple. We need to return an Identifier for our mod resources. Ezpz. The string part of this can be anything you want.

***

```java
@Override
public void reload(ResourceManager manager) {
	...
}
```

This method is our reload handler. We do anything we want in here and it'll run when the resources reload. Note that it has a `ResourceManager` in the parameters which we will use.

***

```java
Map<Identifier, JsonElement> results = new HashMap<>();
```

Our JsonDataLoader expects us to give it a HashMap for the results it gets. So we're pretty much giving it an empty box that it will fill with data. The HashMap has `Identifier:JsonElement` pairs.

***

```java
JsonDataLoader.load(manager, "rituals", new Gson(), results);
```

This is when we actually read the JSON files. The JSONDataLoader takes several parameters.
1. The first is the `ResourceManager` from earlier.
2. The second is a string... and a mildly confusing string at that. This string parameter is labeled as the "dataType" parameter, when in reality it is the sub folder that will be opened and read from. So if I were to pass `apples` into this parameter, then it would read all files from the directory `/resources/data/epitome/apples/`. In my case, I pass it `rituals`, so we are reading all files from the `/resources/data/epitome/rituals/` directory.
3. The third parameter is just a Gson object. It doesn't need anything fancy or anything configured. Just the object.
4. The fourth parameter is that results HashMap box we mentioned earlier. It will contain the results of reading all the files once things are done.

***

```java
for (Map.Entry<Identifier, JsonElement> entry : results.entrySet()) {
	ritualManager.parseRitual(entry.getKey(), entry.getValue());
}
```

And then this last bit is iterating over the HashMap of results and passing the data into the RitualManager's `parseRitual()` method for parsing and saving.
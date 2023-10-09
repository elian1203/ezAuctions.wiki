# API
We tried to make it simple and useful for developers

## Our Events
All events are async. This means that they are not on the main server/region thread. You may need to get the Bukkit scheduler and run a sync task to do Bukkit operations.  
* AuctionBidEvent : Cancellable : Called when a player's bid is about to lock in
* AuctionCancelEvent : Cancellable : Called when an auction is cancelled
* AuctionEndEvent : Not Cancellable : Called when the timer on an auction runs out
*  AuctionImpoundEvent : Cancellable : Called when an auction is impounded
*  AuctionQueueEvent : Cancellable : Called when an auction is about to be added to the queue (or started if empty)
*  AuctionStartEvent : Cancellable : Called when an auction is about to start

## Get the Injector
Most interaction with the plugin requires you to get the injector (events may not require it). This is easily done by accessing the plugin instance.
```java
EzAuctions auctionsPlugin = (EzAuctions) Bukkit.getServer().getPluginManager().getPlugin("ezAuctions");
Injector injector = auctionsPlugin.getInjector();
```

## Using the Injector
You can use the injector to get the services that exist in the plugin such as `AuctionController`, `AuctionPlayerController`, `ScoreboardController`
```java
EzAuctions auctionsPlugin = (EzAuctions) Bukkit.getServer().getPluginManager().getPlugin("ezAuctions");
Injector injector = auctionsPlugin.getInjector();

AuctionController auctionController = injector.getInstance(AuctionController.class);
Auction auction = auctionController.getActiveAuction();
if (auction != null) {
    // cancels the auction and the "true" indicates to return the start fee to the auctioneer
    auction.cancelAuction(true);
}
```

## AuctionPlayer
The AuctionPlayer object stores data for each player such as what they are ignoring (all messages, specific players) and any items they are due (if they logged out before an auction ended, or are in the wrong world when using per-world auctions)

Getting the AuctionPlayer is simple
```java
EzAuctions auctionsPlugin = (EzAuctions) Bukkit.getServer().getPluginManager().getPlugin("ezAuctions");
Injector injector = auctionsPlugin.getInjector();

Player player; // initialized somewhere else
Player playerIdontLike; // initialized somewhere else

AuctionPlayerController playerController = injector.getInstance(AuctionPlayerController.class);
CompletableFuture<AuctionPlayer> future = playerController.getPlayer(player.getUniqueId()); // you can use Player or just the UUID
future.thenAccept(auctionPlayer -> {
	auctionPlayer.setIgnoringAll(true);
        auctionPlayer.getIgnoredPlayers().add(new AuctionPlayerIgnore(auctionPlayer, playerIdontLike.getUniqueId()));
	playerController.savePlayer(auctionPlayer);
});
```

## Using events
Events are easy to use and interact with. See the below example where we restrict auctioning more than 32 diamonds at a time
```java
@EventHandler
public void onAuctionQueued(AuctionQueueEvent event) {
	AuctionData data = event.getAuctionData();
	ItemStack item = data.getItem();
	int amount = data.getAmount();
	if (item.getType() == Material.DIAMOND && amount > 32) {
		AuctionPlayer auctionPlayer = data.getAuctioneer();
		Player player = auctionPlayer.getOnlinePlayer();
		if (player != null) {
			player.sendMessage("You can only auction 32 diamonds at a time!");
		}

		event.setCancelled(true);
	}
}
```
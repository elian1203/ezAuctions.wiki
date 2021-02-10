# API
We tried to make it simple and useful for developers

## Our Events
* AuctionBidEvent : Cancellable : Called when a player's bid is about to lock in
* AuctionCancelEvent : Cancellable : Called when an auction is cancelled
* AuctionEndEvent : Not Cancellable : Called when the timer on an auction runs out
*  AuctionImpoundEvent : Cancellable : Called when an auction is impounded
*  AuctionQueueEvent : Cancellable : Called when an auction is about to be added to the queue (or started if empty)
*  AuctionStartEvent : Cancellable : Called when an auction is about to start

## Get the Auction Manager (manages all the auctions)
EzAuctions.getAuctionManager()

## Getting the current auction
AuctionManager.getCurrentAuction()

## Getting the current runnable (allows for cancelling, impounding, & more)
AuctionManager.getCurrentRunnable()

## AuctionsPlayer
The AuctionsPlayer object stores four things: UUID, if they're ignoring spammy messages, if they're ignoring all messages, and any items they will receive once they log back online

Getting the AuctionsPlayer is simple: <br>
AuctionsPlayerManager.getInstance().getPlayer(UUID)
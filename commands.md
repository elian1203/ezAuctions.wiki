# Commands

* /auction : The base command for the plugin. Shows help for this command
  * Aliases: ezauctions, ezauctions, auctions, auc
* /auction cancel : Cancel your current auction (permission override to cancel others')
  * Aliases: c
* /auction disable : Disable any auctions from starting
* /auction enable : Re-enable auction starting
* /auction ignore : Ignore all broadcasts from the auction plugin
* /auction impound : Take the items from the current auction and cancel it
* /auction info : Get information about the current aution
  * Aliases: i
* /auction reload : Reload the config.yml and messages.properties
* /auction update : Checks for updates to the plugin and downloads them
* /auction remove : Remove your auction from the queue
  * Aliases: r
* /auction scoreboard : Ignore auction scoreboard
  * Aliases: sb
* /auction spam : Ignore spammy broadcasts from the auction plugin (time left, anti-snipe, bids)
* /auction start [amount] [starting price] [increment] [auto-buy] [time] : Start an auction
  * Aliases: s
  * For the amount, you may input a number, "hand," or "all'
* /auction startsealed : Start a sealed auction (same parameters as normal start)
  * Aliases: ss, ssealed, starts
* /bid [amount] : The command used to bid on auctions
  * Aliases: b
  * If no amount is specified, it will go to the lowest possible bid
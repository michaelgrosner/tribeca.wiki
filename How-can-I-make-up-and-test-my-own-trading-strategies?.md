Lets say that you have a great idea about how to profitably make markets and are comfortable getting your hands dirty in some TypeScript.  The steps are quite easy

1. Create a class implementing `QuoteStyle` found in `src/service/quoting-styles/helpers.ts`. The interface gives you:

  a. The latest order book depth of the market. On most exchanges, this is the best 3 price levels. Individual orders are not supported since not all exchanges support that functionality. Last trades in the market are also not yet provided (though reasonably should in the future).

  b. The calculated fair value. 

  c. The current quoting parameters, viewable in the web UI. 

As part of implementing the interface, you'll need to create a new enum member for `QuotingMode` in models.ts. Inside that class you can create any sort of logic logic to create a two-sided market, or return null to signify that there should be no quote in the market.

2. Install the new class alongside the provided list of modes in the `QuotingStyleRegistry` in `main.js`.

3. Rebuild and restart tribeca. 
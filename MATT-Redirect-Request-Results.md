# Redirect Request Results

When used following a [[Request Roll|MATT-Request Roll]] action, this will redirect tokens to different [[landings|MATT-Landing]] based on the results of their roll.

[[https://github.com/ironmonk88/monks-module-wiki/blob/57f5fec99ba72b01e6c566044a0865c134fd41f6/MATT/Filters/Redirect_Request_Results/Redirect_Request_Results.png]]

## Passed Tokens Go To

The name of the [[Landing|MATT-Landing]] to redirect passed tokens to. Spaces, symbols, and capitalization must match.

This field accepts [[Handlebar Expressions|MATT-Handlebar Expressions]].

## Failed Tokens Go To

The name of the [[Landing|MATT-Landing]] to redirect failed tokens to. Spaces, symbols, and capitalization must match.

This field accepts [[Handlebar Expressions|MATT-Handlebar Expressions]].

## Continue to Landing

The name of the [[Landing|MATT-Landing]]; this thread will run with both sets of tokens after the pass or failure threads are completed; spaces, symbols, and capitalization must match.

This **will not** wait for any additional threads that may branch off of the pass or failure threads however.

## Notes
* Requires [[Monk's Tokenbar]] to be installed and active.
* $\color{red}{\textsf{Warning}}$: This action can result in [[Infinite Loops|MATT-Infinite Loops]] and crash your Foundry. Use responsibly.

# Sample Tiles That Use This Action

* [[Request Roll, Basic Success & Failures\|ST-Request Roll Basic Success and Failures]]
* [[Request Roll, Count Success & Failures\|ST-Request Roll Count Success and Failures]]
* [[Split the Party Trap\|ST-Split the Party Trap]]

# Page Last Updated
* Foundry 12.330
* MATT 12.02
* Tokenbar 12.02
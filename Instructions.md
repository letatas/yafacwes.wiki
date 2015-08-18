|Code|Name|Since|Parameter|Description|
|:--:|:--:|:---:|:-------:|-----------|
|0|`NULL`|0.1|-|Kills the EV|
|1|`LEFT`|0.1|-|Turns the EV direction 90 degrees on the left|
|2|`RIGHT`|0.1|-|Turns the EV direction 90 degrees on the right|
|3|`NOP`|0.1|-|Does nothing, the EV continues with the same direction|
|4|`WALL`|0.2|-|Makes the EV's next position to be where it was|
|5|`STOP`|0.2|-|Prevents the EV to move|
|6|`PUSH`|0.3|position or array of positions|Pushes referenced slot (relative to current slot) onto stack. Or - with array parameter - pushes referenced slots (relative to current slot) onto stack.|
|7|`POP`|0.3|position or array of positions|Pops top of stack onto referenced slot (relative to current slot). Or - with array parameter - pops count stack elements onto referenced slots (relative to current slot)|
|8|`ADD`|0.3|-|Adds parameters of the two top most elements of the stack.|
|-|`PUSHA`|_future_|(x,y)|Pushes referenced slot (absolute) onto stack|
|-|`POPA`|_future_|(x,y)|Pops top of stack onto referenced slot (absolute)|
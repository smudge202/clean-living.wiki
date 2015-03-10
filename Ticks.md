Engine ticks is a configurable option that determines when an event occurs. A subscriber can request that it is invoked every unit of time, and this is translated in the engine to the corresponding ticks.

By allowing components to subscribe to the game engine and request specific units of time, each component is highly modular, allowing optimization and balance to occur independently of the game engine.

### Example
10 ticks a second, i.e each tick = 0.1
The hunger component wants to be invoked every second.

Therefore every 10th tick the engine can invoke the hunger component.

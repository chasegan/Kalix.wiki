**Ordering vs demands** 

I want to help modellers by clearly differentiating between orders (which informs operations) and demands (by which I mean consumptive demand at the extraction point). In Source, although you can order without extracting, and you can extract without ordering, the two concepts are confusingly entangled. The idea would be to separate these two quantities so they can be reasoned about and controlled more easily.

Source restricts extractions when flows are not enough to meet downstream orders, but uses a priority system to provide extra control. This conservative operation tries to share shortfalls between all users but tends to push them towards upstream users (downstream users benefit from any flows ultimately exceeding conservative estimate). IQQM supplies users first-in-best-dressed but also had a priority system so that HP users got their water. This is easier to understand, and moe efficient, but pushes shortfalls downstream.

**Order arrays and travel times**

In Source, orders do not target a specific storage, and are instead intended to be met my the system. Because of this, the ordering time is unknown, and orders consist of an array of values describing how much water is required if it arrives today, +1 day, +2 days, +3 days, etc. When there is a fixed ordering time most of these values are irrelevant. Not only are they irrelevant, but they kill usability by obfuscating what's going on. Evidence that this system is overkill:

- A common hack for various problems is killing orders and reordering. This generates a single value (copied out across the whole array?)
- Harmony operation at confluences doesn't work unless both paths have the same travel time.

A simpler ordering system worked fine for IQQM and is encouragement to follow suit. In IQQM, orders are scalar values… “Hey storage, release this today”. Orders were directed at a specific storages. They still propagated up the network (because you could record them anywhere) but they had a target storage, and the demand node placing the order had to know how long (a constant) it was going to take to arrive.

**The ordering phase**

The ordering phase is a planning phase whereby we are forced to make lots of decisions ahead of time.

As an example, consider a dam supplying demands downstream of an unregulated confluence (with minimal travel time). During the ordering phase, the confluence does not know what natrual flows are coming down the trib, and it resorts to a recession model. The behaviour is different if you place the inflow directly on the reach, because the orders are adjusted to the anticipated inflow. Why should such a trivial structural difference cause a different modelling result?

In practice the operator will use a live estimate of the inflows when deciding the dam release.

I need to think this through more, but I like the idea of Kalix making operational decision as late as possible. This might mean mixing the ordering phase into the flow phase. Maybe phases happen on a reach-by-reach basis… e.g.

- Nodes run in the order they are defined in the model file.
- This will typically start with processing flows through unreg reaches.
- Eventually we get to a node that needs to make an operational decision. This triggers ordering calculations. **Leaving the decision to the latest responsible moment** is principle in Lean project management and software development.
- In that phase we calculate just the orders we need to make the operational decision. Need to think about how we know what is needed, and how we cache the details just in case we need them for an operational node (e.g. splitter) further down.
- We want functions to be very clear about whether they are seeing new values or old values. The top-to-bottom execution order helps.

# Summary of goals

- Separate concepts of demand and orders
- First in best dressed
- Priority groups
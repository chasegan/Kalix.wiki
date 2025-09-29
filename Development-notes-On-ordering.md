# Ordering

Source's ordering system uses an array of orders. This is a seemingly nice idea, but it leads to real difficulty for modellers in debugging or controlling simulation of river operations.
- At every location there's an array of orders, order_i is the requested flow if it is going to arrive in i days.
- The length of the array is the maximum travel time.
- This array propagates up the network each day (travelling the whole network at the speed of light) updating values as it moves from one node to the next.

A more transparent (and/or simpler) system is probably better for most applications.

# Demands and ordering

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

**Pumping pools?**

I want supply points to have some flexibility allowing them to take ordered water even if it doesn't show up exactly on the day.

The way this works in real life is that pumps are often sitting in pools which can be drawn down a bit if the timing of the release doesn't match the demand to-the-hour.

The pool would sit there full (not impacting the mass balance). Reg demands would draw on the pool (maybe a reasonable vol for the pool is 1 day demand in many cases) and if delivery is delayed a bit it fills back up whenever it comes.

These shouldn't evaporate or seep. That would be giving them too much physical meaning. 

This would give modellers a simple and effective way to remedy modelling artifacts related to timing of orders. The pumping pool feature should be readily available for use within the extraction point (user). Modellers can opt out by just not using them.

# Summary of goals

- Separate concepts of demand and orders
- First in best dressed
- Priority groups
A space for questions that have been asked (often more than once), and a record of the current answer.

# Model inputs, functions, and results?

Are these three separate things, or are they really just the same? I guess the question is really about whether they are managed in the same place within in the model software, and whether they can all be used in the same ways. 

Consider Source. Here you have model results (held in the Result Manager), and you have input data (held in Data Sources), and then you have functions (which are held in the Function Manager). 

- You can’t record inputs.
- You can’t use results in functions (without creating modelled variables).
- You can’t use inputs in functions (without creating timeseries variables).
- You can’t use model results in places normally reserved for

Functions  and which are calculated from inputs or results, via timeseries variables and modelled variables respectively).

# Is postprocessing part of the model?

**Discussion:**
This question comes from the idea that we need some postprocessing somewhere (model or optimiser) to calculate objective functions. 

**Answer:**
I think there will be some postprocessing as part of the model:
- every model will have a water balance.
- every model will have the ability to calculate objective functions etc.
However I don't really want to hook any sort of python script (or similar) directly into the model. The model should be thought of as a function that lives within larger analysis workflows, not the other way around.

# What about units?

**Answer:**

Support for arbitrary units in the model opens the door to error and misinterpretation. There is no good reason for that. Just pick something sensible, be clear, and commit fully.
- Volumes in ML
- Flows in ML/timestep
- Catchment areas in km2
- Levels in m
- Reservoir areas in km2 (note departure from Fors)

# How to we guarantee mass balance?

**Option 1: Let it be**

This means just do the hydrology and use the results. There will be calculation errors bubbling up through floating-point precision math, and possibly also through the use of numerical approximations. We can hope that these are small, but in practice we know users will use poorly-behaved storage curves etc. We can’t take the risk blindly so then we need to employ safety measures e.g. track network mass balance and throw an error if it exceeds acceptable thresholds.

This is basically what Source does.

**Option 2: Force it at a float level**

This is a variation of the above whereby we soak up any errors within the node. For example we calculate all the fluxes for a node, and then if they don’t add up to zero we push the error into the one of the fluxes. So at the end of executing the node we have a set of fluxes that add up to zero within 16 significant figures (double precision). Assuming our largest fluxes are <27,200,000 ML (that’s the Three Gorges Dam volume) then our errors will still be <1L.

This sounds nice but there are some devils in the details. 

- It might be tempting to scale all the fluxes proportionally to absorb the error, but we can’t accept this because it would result in things like a storage only releasing 999.9 ML/d when we asked for 1000 ML/d and there’s no good reason for the shortfall except that our math was bad.
- So we need to be strategic about where the errors are pushed. Generally it might be acceptable to push them into the storage volume (for nodes that have storage) except if it would cause the volume to go into an illegal value, e.g. a negative or beyond some operational limit.
- Thus the best answer might be to write a heuristic rule within each node (an if… else tree), that decides the most appropriate place to jam the error.

**Option 3: Quantize water and force mass balance precisely using integer calcs**

One way this could be done is to quantize all fluxes at a finite precision (e.g. 1 ML or 0.1 ML) and force mass balance at the end of each node execution. The problem with this is that cumulative rounding errors can result in significant bias for small fluxes. E.g. [0.3, 0.3, 0.3, 0.3, 0.3, 0.3, 0.3] —>[0, 0, 0, 0, 0, 0, 0, 0] so for something where the weekly total should be 2.1, our answer is 0. Arguably you could just use a smaller unit (e.g. 1 cumec = 1000L, or 1L) and cumulative rounding errors would be smaller. 

If we had units of 1L, the maximum quantity we could represent is 9,223,372,036 GL. That is certainly enough for representing physically realistic values. But if users do things like define functions with values 1e35, then we’re screwed. I’d much rather have the comfort of a double.

**Option 4: Fix it at the point of reporting**

The standard IQQM output format reported everything as 1 ML integers. The reporting code carried the remainder into the subsequent value, thereby avoiding accumulation of errors discussed in Option 3. E.g. [0.3, 0.3, 0.3, 0.3, 0.3, 0.3, 0.3] —>[0, 0, 1, 0, 0, 1, 0, 0]. This is okay, but results in a little bit of awkwardness.

# One routing algorithm to rule them all?

Before we get into exploring specific options here is the landscape we’re in. Storage routing is where your flow is some function of the storage volume, so...

**Inflow bias, x** Do we care if we use the inflow or outflow as our index flow? Not really. Both can get the job done, and if you have many divisions the solutions converge anyway. An inflow bias x=1 has an advantage that the storage volume can be directly calculated from the inflow and that’s why Fors uses it.

**Divisions** The main reason for subdividing reaches is to maintain numerical stability in the solution. It does have an effect on the behaviour, but in practice I’ve never seen anyone adjust the number of divisions in order to achieve a certain hydrologic behaviour. Note that if x=0, numerical stability is a non-issue and we could have ndivisions=1 (this is the default combo in Source).

**Temporal bias, y** If we have inflow bias x=0, then we have a choice. The default assumption is that the daily outflow is tied to the end-of-day volume, but it could be tied to the start-of-day volume. While this would make the calcs really simple, it doesn’t work in a network. The outflow would happen the day after the node swells. If the flows get held up overnight at each node there is no way for a flow to pass through a series of routing nodes in a a single timestep. It would also be weird for reporting if V and Q didn’t peak on the same day.

**Net evaporation** Qld doesn’t use reach evaporation and rainfall. We could easily relegate the job of reach evaporation and rainfall to a dedicated node type. This is a very agile idea because we can extend the routing node later if we want (maintaining backward compatibility on the routing node).

**Other fluxes** Source supports some other fluxes on the routing node, but there’s no burning need for this.

**Optional lag** IQQM had pure lag built into each routing link. This is programmatically easy and would simplify the model structure (and possibly ordering). The only issue we need to manage is that the storage volume will now be comprised of two parts, (1) the storage volume associated with the lag behaviour, (2) the storage volume associated with the storage routing behaviour. And only the latter volume participates in the storage routing equation. That’s fine. 

**Solver** We want this to be fast. The Backward Euler strategy revolutionized storage nodes by making them faster, more robust, and more predictable. Any reductions in accuracy were completely ignored 🤭 and we all were happy to finally have something more practical. This is the kind or discovery that fuels the Kalix fire for me, and I think we can bring the same idea into routing nodes. Actually the Fors approach, with x=1, already has the same advantages as Backward Euler because the storage vol is related to the inflow through a simple table, and the outflow volume follows simply.

The proposed approach to routing in Kalix based on the above:
- We just want 1 routing node. It should do lag + PWL.
- Make a dedicated node type for reach evaporation and rainfall, and exclude it from our routing node.
- For reasons discussed above, we will have temporal bias y=1 same as everyone else, which means that the reference flow is related to the *final* storage volume.
- The ideal option would be to have a Backward Euler approach to solving routing with x=0 and default #divisions=1

**Dead storage has been requested by some users**

Have to consider whether this is a worthwhile improvement. Dead storage, including waterholes and bedsands, can probably be represented effectively using a storage node in combination with a basic routing node. Building dead storage into a routing node would simplify node structure of some models, however this comes at the cost of:
- making nodes and models more complex to reason about
- making nodes slower
- violating my self-imposed principle which says "don’t creating compound nodes"
If you decide to put it in, you can follow technical specs provided by Davo (https://drive.google.com/drive/folders/1Uyipd_9meozlIWRuODYKepmrXawm89vd?usp=sharing)

# What do I want to do about uncertainty?

I guess this is a question about the integrated tooling. Off the cuff, here is what we need to support a range of work related to uncertainty:
- Metropolis-style optimisers (DREAM)
- Ensembles of runs (for CC or sensitivity)

# TOML or INI

I like the idea of a lazy (or lets say very tolerant) sort of TOML format. Overall I like the style and features, but there is a little too much ceremony with how you need to specify values. The old INI format is like TOML, but not as rich or as complex. Somewhere between those two might be a nice balance.
Coincidentally, I recently found the following post on GitHub which validates my feelings exactly: https://github.com/madmurphy/libconfini/wiki/An-INI-critique-of-TOML.

> “It is possible that at some point TOML designers will fix [the issues]. If they will do so, they will finally end up re-inventing INI files”.


Existing tools:

- Rust has several crates for parsing TOML.
    - Option 1: **toml-edit**
    (https://crates.io/crates/toml_edit) has 100’s of millions of downloads. It round-trips toml files but usage appears to be a little bit complex. Hopefully it’s simple if I don’t need all the features.
    - Option 2: **toml**
    https://docs.rs/toml/latest/toml/
    ****I suppose this is the most-used toml library, also with 100’s of millions of downloads. This is compatible with rust’s Serde serialization framework. https://serde.rs/. Maybe that means I can just throw the whole model at it and see what happens? The thing is, I don’t want to serialize all the properties of all the nodes… not even all the public properties. I want to be more strategic than that. **I DONT NEED THIS MUCH INBUILT POWER**
    - Option 3: **decent-toml-rs-alternative**
    https://crates.io/crates/decent-toml-rs-alternative this was a fork of toml-rs, which does not depend on serde. This makes compilation quicker, but may do away with some features compared to toml-rs. This library has only 10_000 downloads. Not sure about this one. **NOT ENOUGH USERS**
- Rust has several crates for parsing INIs. Here is a link to search results on [crates.io](http://crates.io/): https://crates.io/keywords/ini. Some standout ones are listed directly below.
    - Option 1: **ini**
    (https://crates.io/crates/ini) is built on top of configparser (https://crates.io/crates/configparser) and provides an easy way to parse to, and from, files or strings. Config parser has no dependencies, making this a relatively lightweight choice. The result is a `HashMap<String, HashMap<String, Option<String>>>`.
    - Option 2: **rust-ini**
    (https://crates.io/crates/rust-ini)
    This is the most downloaded ini library on [crates.io](http://crates.io/). The reason this is not my #1 choice is that the result involves bespoke structs. Thus any code I write against this library could not be used with another parser (e.g. a TOML parser).
    - Option 3: **tini** 
    https://crates.io/crates/tini is a Tiny INI parser. This one has really nice in-built functions for formatting complex structures, e.g. lists of values, into string properties.
    - Option 4: **ini-roundtrip**
    (https://crates.io/crates/ini-roundtrip)
    This is a new library (with 26,000 downloads in four months) that claims to round-trip INI files. That’s really awesome! … but… the result is just a list of items, with no relationship between sections and key-value pairs, so we’d have to write significant logic to parse the model. **NOT SUITABLE.**
    - Option 5: **light-ini**
    (https://lib.rs/crates/light-ini) 
    A lightweight event driven parser which doesn’t load things until you need them. This is interesting for the GUI, but I suppose we’ll be doing that in Java. This might just add overheads for our basic needs. **NOT SUITABLE.**
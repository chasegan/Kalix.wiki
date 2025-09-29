# The data cache

The data cache is an amalgamation of the input data, result manager and function variable manager. 

Everything in the data cache is a timeseries (note below). Every series has equivalent accessibility regardless of how the data is populated (a timeseries input, model result, or function result). Nodes access series based on the name during initialisation, and subsequently by integer. An optional offset specifies the temporal offset, if you don’t want today’s value. Anything more complex (e.g. max over 90 days) needs to be done using a function.

*Note: I'm not sure if I'll use my timeseries struct to store data in the cache, since I don't need to store dates for each series*.

# About dates and timestamps

For the benefit of simplicity and speed, I think I want all series in the data_cache to have the same shape. This means they all have the same start date, and length. By having it like this, I don’t need to worry about the timestamps for each series. The data cache can know what index we are up to … simply counting the .

One implication of this is that loading data in is probably a two-step process. (1) Read the data files into timeseries and then, (2) copy the relevant values into the data cache. That is fine.

The data_cache should keep track of the number of model steps that have passed, and the date (integer representation). Nodes can get these values from the data_cache if they ever need them.

# Data names

The names of series in the data cache must be unique. These names (maybe I should refer to them as “data paths”) may only contain alphanumeric chars (a-z and 0-9), periods (”.”), and underscores (”_”). They must begin with an alphabetical character (”a”-”z”) and must not have multiple periods in succession (e.g. “..”). This should give us the ability to have conceptual folders using periods as the delimiter. While it is forbidden to start variable names with periods, we may use periods when referring to variables from functions. In this context the periods indicate we are using relative paths, where the single period (“.”) refers to the current directory and the double period (”..”) refers to the parent folder.

*Note: we should be similarly restrictive with node names, but also disallow “.” anywhere within the node name so that node names may be used within a data path without interfering with the folder structure.*

# How it works

**How input data works**

Inputs are defined within the model file. The user specifies a data files to be loaded, and a name to be used as a reference for the data within the data_cache.

When the model is loaded, the data is loaded into the data_cache and named accordingly.

**How input data is used in nodes**

Nodes depend on timeseries data in various ways (inflows, rainfall, evap, demands, etc). Node definitions may include the name of the appropriate data within the data_cache.

During node initialisation, the nodes call a data_cache function to look up the data name within the data_cache, and return the corresponding data index. The index allows nodes faster access to the data during the model run.

**How results are written by nodes**

Different node types can record different types of model results. The modeller can choose what to record (or not) as part of the node definition. Internally, this is done by setting an ***Option<usize>*** property to ***Some(0)*** or ***None***. 

During node initialisation, for any results set to ***Some(0)*** the node prepares an appropriate name for the data (e.g. *“nodes.inflow1.dsflow”*) and tells the data_cache to prepare a new series and return the idx. The node subsequently remembers the idx by replacing the Option<usize> value e.g. ***Some(123)***. 

During the model run, at the end of the flow phase at each node, the node sends each result to the data_cache. For each result, it tells the data_cache the value (u64) and the index (usize, e.g. ***123***) for where to store the result.

**How functions work**

?


---
okf_version: "0.3"
title: "Algorithm Errors and Setup"
description: "Errors encountered during exections that seem to be part of the algorithm."
---
## CoastalQ errors


### Issue - failed runs
@timestamp
@message
1
2026-12-08T16:21:48.510Z
Traceback (most recent call last):
2
2026-12-08T16:21:48.512Z
~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^
3
2026-12-08T16:21:48.512Z
return _read(filepath_or_buffer, kwds)
4
2026-12-08T16:21:48.512Z
File "/app/env/lib/python3.13/site-packages/pandas/io/parsers/readers.py", line 300, in _read
5
2026-12-08T16:21:48.512Z
handle,
6
2026-12-08T16:21:48.512Z
delta_partition.load_edge_weights(delta_network_dir)
7
2026-12-08T16:21:48.512Z
newline="",
8
2026-12-08T16:21:48.512Z
File "/app/coastalQ/delta_partition.py", line 97, in load_edge_weights
9
2026-12-08T16:21:48.512Z
parser = TextFileReader(filepath_or_buffer, **kwds)
10
2026-12-08T16:21:48.512Z
)
11
2026-12-08T16:21:48.512Z
networks_directory, self.delta_name, f"{self.delta_name}_reaches.csv"
12
2026-12-08T16:21:48.512Z
FileNotFoundError: [Errno 2] No such file or directory: '/app/coastalQ/delta_networks/dneiper/dneiper_reaches.csv'
13
2026-12-08T16:21:48.512Z
^
14
2026-12-08T16:21:48.512Z
^^
15
2026-12-08T16:21:48.512Z
run_coastwide(Path(args.mntdir), args.reachfile)
16
2026-12-08T16:21:48.512Z
~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
17
2026-12-08T16:21:48.512Z
))
18
2026-12-08T16:21:48.512Z
f,
19
2026-12-08T16:21:48.512Z
...<6 lines>...
20
2026-12-08T16:21:48.512Z
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^
21
2026-12-08T16:21:48.512Z
handle = open(
22
2026-12-08T16:21:48.512Z
)
23
2026-12-08T16:21:48.512Z
storage_options=self.options.get("storage_options", None),
24
2026-12-08T16:21:48.512Z
File "/app/env/lib/python3.13/site-packages/pandas/io/common.py", line 926, in get_handle
25
2026-12-08T16:21:48.512Z
reaches = pd.read_csv(os.path.join(
26
2026-12-08T16:21:48.512Z
File "/app/run_coastalQ.py", line 158, in <module>
27
2026-12-08T16:21:48.512Z
File "/app/env/lib/python3.13/site-packages/pandas/io/parsers/readers.py", line 1645, in __init__
28
2026-12-08T16:21:48.512Z
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
29
2026-12-08T16:21:48.512Z
...<3 lines>...
30
2026-12-08T16:21:48.512Z
self.handles = get_handle(
31
2026-12-08T16:21:48.512Z
self._engine = self._make_engine(f, self.engine)
32
2026-12-08T16:21:48.512Z
File "/app/env/lib/python3.13/site-packages/pandas/io/parsers/readers.py", line 873, in read_csv


### Fix

the issue was that the dneiper/dneiper_reaches.csv was missing, as "dneiper" was mispelled as dnieper in the file names. this has been fixed in 4.0.1


## CoastalQ running 140k times
### Issues 
an index is provided to the command, and was used on each reach. This didn't get used in the algorithm, so it wsa processing all reaches for all deltas every run.

### Fix
Fix is to remove the "map" function from the coastalQ batch job, and only run it once.

Aside from `load-files.sh`, all the files in `*/benchmark/datasets/` convert datasets between different formats.

## Dataset Formats
The SNAP format is
```
src1 dst1
src1 dst2
src1 dst3
...
src2 dst1
src2 dst2
...
```
while the adj or adjacency format is
```
src1 dst1 dst2 dst3 ...
src2 dst1 dst2 ...
```

Mizan requires SNAP, while Giraph, GPS, and GraphLab all use adj.

The datasets in `~/datasets/` on the master machine are named as `graph.txt` for the SNAP version, `graph-adj.txt` for the adj version. Furthermore, regular directed graphs are named `graph*`, while undirected weighted graphs (used in DMST) are named `graph-mst*`. For example,

| Graph             | Format                                    |
| ----------------- | ----------------------------------------- |
| orkut.txt         | directed graph in SNAP format             |
| orkut-adj.txt     | directed graph in adj format              |
| orkut-mst.txt     | undirected, weighted graph in SNAP format |
| orkut-mst-adj.txt | undirected, weighted graph in adj format  |


## Format Converters
`mst-convert.cpp` converts a sorted SNAP graph to an unsorted, undirected SNAP graph, with unique random edge weights. `snap-convert.cpp` converts from SNAP to adj, and `snap-revert.cpp` converts from adj to SNAP.

The bash script `convert-mst.sh` is a wrapper for `mst-convert.cpp`, which sorts the input and output. Graphs outputted by this are saved as `*-mst.txt`.

Similarly, `convert-adj.sh` is a wrapper for `snap-convert.cpp`, which outputs the `*-adj.txt` graphs.
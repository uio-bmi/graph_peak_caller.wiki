This guide describes how to use Graph Peak Caller and *vg* to run a whole graph-based ChIP-seq pipeline, going from raw ChIP-seq reads to peaks on a graph. This guide assumes you are comfortable using the command line. Note that Graph Peak Caller and vg also can be used on a set of pre-built graphs using your web browser at [https://hyperbrowser.uio.no/graph-peak-caller](https://hyperbrowser.uio.no/graph-peak-caller). 

# Prerequsites
* You need to have your own vg graphs or use one of the graphs that we provide (see below).
* Note that if you want to work on a whole-genome human reference graphs, you should have at least 70 GB of RAM available (this is what the vg indices use when loaded into memory). Drosophila Melanogaster and Arabidopsis Thaliana requires much less RAM, and a typical laptop will suffice to follow this tutorial for one those species.
* You need to have [vg](https://github.com/vgteam/vg) installed on your system. 
* This guide assumes you have single-ended reads.

# Step 1: Prepare your graphs
Since we are doing peak calling for a species, we want to have one graph for every chromosomes. This let's us run peak calling on every chromosome independently (and in parallel) and merge the results in the end. 

* If you want to use our prebuilt and preprocessed graphs for either Drosophila Melanogaster, Human or Arabidopsis Thaliana, these can be downloaded by clicking on one of the links below.
  - [Human whole-genome Graph](). **Warning**: Requires at least 70 GB of RAM to use. Also, a typical ChIP-seq experiment can take hours.
  - [Drosophila Melanogaster]()
  - [Arabidopsis Thaliana]()
* If you want to use your own vg graph files or build your own graphs from scratch, e.g. using a vcf, follow [this tutorial]()

The rest of this tutorial assumes you are using the *Drosophila Melanogaster* graphs. If you are using other graphs, all these steps will be similar, except that you will need to change the list of chromosomes we use with the relevant chromosomes for your set of graphs.

# Step 2: Initing parameters
We will init some required parameters by assigning them to variables. This way, we don't need to write them many times in the rest of the pipeline. Run these lines on your command line:

```
read_length=50  # Change this number to the read length of your raw reads
fragment_length=200  # Change this number to the fragment length of your raw reads
graph_dir=path/to/your/graphs/
```

If you don't know the fragment length of your raw reads and you don't care about perfect results, you can choose an arbitrary number (e.g. 200). You can also use `macs predictd -t you_reads.fq` to let macs predict the fragment length. 

`graph_dir` should be the directory where you have all your graph files (.nobg files, vg json files etc).


# Step 3 (Optional): Filter/trim you raw reads
You might want to filter/trim your raw ChIP-seq reads in order to remove adapters and parts of reads with low quality. You can e.g. use [Trim Galore](https://github.com/FelixKrueger/TrimGalore/blob/master/Docs/Trim_Galore_User_Guide.md) to do this. 

# Step 4: Map reads to the graph
Assuming you have your reads in reads.fq, we simply call `vg map` to map our reads to the graph:
```
vg map -f reads.fq -x $graph_dir/wg.xg -g $graph_dir/wg.gcsa > mapped.gam
```
Change wg.xg and wg.gcsa to the file names of your indices. Mapping typically takes a few hours if run on a laptop. Note that `vg map` has a lot of parameters that can be tweaked, some of which might improve mapping (especially if mapping to a huge graph).

If you also have a set of control reads, this is the time to also map these.

#

This guide describes how to use Graph Peak Caller and *vg* to run a whole graph-based ChIP-seq pipeline by doing Peak Calling on each chromosome and merging the results. This guide is aimed at advanced users, and assumes the users to be comfortable using the command line. Note that Graph Peak Caller and vg also can be used on a set of pre-built graphs using through your web browser at [https://hyperbrowser.uio.no/graph-peak-caller](https://hyperbrowser.uio.no/graph-peak-caller). 

# Prerequsites
* You need to have your own vg graphs or use one of the graphs that we provide (see below).
* Note that if you want to work on a whole-genome human reference graphs, you should have at least 70 GB of RAM available (this is the size of the vg indices when loaded into memory). Drosophila Melanogaster and Arabidopsis Thaliana requires much less RAM, and a typical laptop will suffice to follow this tutorial for one those species.
* You need to have [vg](https://github.com/vgteam/vg) installed on your system. 
* This guide assumes you have single-ended reads.

## Step 1: Prepare your graphs
Since we are doing peak calling for a species, we want to have one graph for every chromosomes. This let's us run peak calling on every chromosome independently (and in parallel) and merge the results in the end. 

* If you want to use our prebuilt and preprocessed graphs for either Drosophila Melanogaster, Human or Arabidopsis Thaliana, these can be downloaded by clicking on one of the links below.
  - [Human whole-genome Graph](). **Warning**: Requires at least 70 GB of RAM to use. Also, a typical ChIP-seq experiment can take hours.
  - [Drosophila Melanogaster]()
  - [Arabidopsis Thaliana]()
* If you want to use your own vg graph files or build your own graphs from scratch, e.g. using a vcf, follow [this tutorial]()

The rest of this tutorial assumes you are using the *Drosophila Melanogaster* graphs. If you are using other graphs, all these steps will be similar, except that you will need to change the list of chromosomes we use with the relevant chromosomes for your set of graphs.

## Step 2: Initing parameters
We will init some required parameters by assigning them to variables. This way, we don't need to write them many times in the rest of the pipeline. Run these lines on your command line:

```
read_length=50  # Change this number to the read length of your raw reads
fragment_length=230  # Change this number to the fragment length of your raw reads
graph_dir=path/to/your/graphs/
```

Use read length 50 and fragment 230 if you want to use our Drosophila Melanogaster example data. If you don't know the fragment length of your raw reads and you don't care about perfect results, you can choose an arbitrary number (e.g. 200). You can also use `macs predictd -t you_reads.fq` to let macs predict the fragment length. 

`graph_dir` should be the directory where you have all your graph files (.nobg files, vg json files etc).


## Step 3 (Optional): Filter/trim you raw reads
You might want to filter/trim your raw ChIP-seq reads in order to remove adapters and parts of reads with low quality. You can e.g. use [Trim Galore](https://github.com/FelixKrueger/TrimGalore/blob/master/Docs/Trim_Galore_User_Guide.md) to do this. 

## Step 4: Map reads to the graph
If you want example reads for Drosophilia, you can download some from [ENCODE here](https://www.encodeproject.org/files/ENCFF888CHA/@@download/ENCFF888CHA.fastq.gz).

Assuming you have your reads in reads.fq (fq.gz file ending is also fine), we simply call `vg map` to map our reads to the graph:
```
vg map -f reads.fq -x $graph_dir/wg.xg -g $graph_dir/wg.gcsa > mapped.gam
```
Change wg.xg and wg.gcsa to the file names of your indices. Mapping typically takes a few hours if run on a laptop. Note that `vg map` has a lot of parameters that can be tweaked, some of which might improve mapping (especially if mapping to a huge graph).

If you also have a set of control reads, this is the time to also map these.

## Step 5: Filter your mapped reads
`mapped.gam` now contains all your reads, also those that did not map well. We use `vg filter` to filter out bad mappings:
```
vg filter -r 0.95 -s 2.0 -q 60 -fu mapped.gam > filtered.gam
```

Again, you can play around with the different parameters of `vg filter`. We don't go into details on what these mean here. If you have a control track, make sure to also filter that. Filtering will typically take 5-30 minutes.

## Step 6: Convert your filtered reads to json
Graph Peak Caller only accepts mapped reads in JSON format, since Python Proto is very slow compared to JSON. Converting to json using vg is simple:
```
vg view -aj filtered.gam > filtered.json
```

## Step 7: Run peak calling
We are finally ready to start peak calling. Since we have multiple chromosomes, we will do this in two steps. We will first predict p-values on each chromosome, and then run peak calling using these p-values (in order to do correct multiple testing adjustment). You can choose to only run peak calling on a few chromosomes if you want to speed things up.

We will store the list of chromosomes that we want to do peak calling on in a variable, in order to write less code later. Note that this list needs to match your graph names: If your graphs are called 1.nobg, 2.nobg,... etc, your list will be "1,2,... etc". If your graphs are called chr1.nobg, chr2.nobg,... etch, your list will be "chr1,chr2,... etc". If you created vg graphs yourself, the names will depend on your input vcf and fasta file.

If you are using our Drosophila Melanogaster graphs, this will give you the complete set of chromosomes:
```
chromosomes="chr3R,chr3L,chr2R,chr2L,chrX,chr4"
```

If you are using our 1000 genomes human graphs, you can use this:
```
chromosomes="1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,X"
```

### Run peak calling until p-values are computed
Since we are splitting the Peak Calling into separate processes for each chromosome, we ned to send in the total number of unique reads (for all chromosomes) and total genome size in order for the peak caller to correctly predict the background signal. If you do not know the total number of unique reds you have, this one-liner will give you that in a few minutes:
```
unique_reads=$(pcregrep -o1 '"sequence": "([ACGTNacgtn]{20,})"' filtered.json | sort | uniq | wc -l)
```

Also, set `genome_size` to the "linear genome size". You can use 3100000000 for the human graph and 98000000 for Drosohilia Melanogaster:
```
genome_size=98000000
```

Make sure that the $fragment_length and $read_length that we created at the beginning of this tutorial are still set:
```
echo $fragment_length
echo $read_length
```

You can now start peak calling for all your chromosomes by running the following script. Note the `&` at the end of the line, which means that peak calling for each chromosome will start as a separate background process. Omit this if you do not want to run each chromosome in parallel. If you have a control track, change the second `filtered.json` to the name of your control read file, and change `False` to `True`. You can always type `graph_peak_caller callpeaks_whole_genome` for an overview of the different parameters.
```
for chromosome in $(echo $chromosomes | tr "," "\n")
do
    graph_peak_caller callpeaks_whole_genome $chromosome $graph_dir/ $graph_dir/ \
            $graph_dir/linear_map_ filtered.json filtered.json "" False \
            $fragment_length $read_length True $unique_reads $genome_size &
done
```

On the human reference graph, this will take several hours. On Drosophila Melanogaster, this should take about half an hour for the biggest chromosome.

Wait until all chromosomes have finished before continuing.

### Final step, run callpeaks from pvalues:
You now have a set of files containing the pvalues. In the final step, we are simply computing q-values (adjusted pvalues) for each chromosome, using all the pvalues:

```
for chromosome in $(echo $chromosomes | tr "," "\n")
do
	graph_peak_caller callpeaks_whole_genome_from_p_values $chromosome $chromosome \
		$graph_dir/ \
		$graph_dir/ \
		$graph_dir/linear_map_ \
		filtered.json filtered.json "" False $fragment_length $read_length &
done
```

This should only take a few minutes, even for big chromosomes.


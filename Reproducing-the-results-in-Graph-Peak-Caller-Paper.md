The results presented in the Graph Peak Caller Paper are produced through Jenkins, and are re-run every night. The latest experiment report is available [here](http://ivarg.ddns.net:8080/job/graph_peak_caller_benchmarks/HTML_Report/).

If you wish to re-run these experiments yourself, or get a quick access to the scripts used, you can easily pull our docker repository. All the experiments on Arabidopsis Thaliana should be possible to run on a normal laptop as long as there is enough disk space to store the raw fastq reads and alignments (which quickly will be a few hundre gigabytes). However, it is easy to only run a subset of the transcription factors.

## Step 1: Pull our docker repository
```
docker pull ivargr/graph_peak_caller
```
If you don't have docker installed, check out [these instructions](https://docs.docker.com/install/). On Ubuntu, you should be able to install Docker easily with `sudo apt install docker.io`.

## Step 2: Run the docker container
This can e.g. by done by doing:
```
docker run -it ivargr/graph_peak_caller
```

You are now inside the "virtual machine" where all software and data is.

## Step 3: Start the analysis
Navigate to the Graph Peak Caller benchmark directory and run the jenkins.sh script (this is the same that is run on our jenkins server every night):
```
cd /home/graph_peak_caller/benchmarking/
git pull origin master  # To make sure you have newest code, alternative checkout the version you want to use
./jenkins.sh /home/data/arabidopsis/
```

Note that you can edit the `jenkins.sh` file as you want. For instance, you can comment out lines so that you only are running one or a few transcription factors. Running everything on a laptop might take a day or two. This will be a lot faster on a cluster or server with access to multiple cores, as `vg map` can use all available cores.

Note that you can also run the Drosophila Melanogaster and human experiments by downloading their data and sending in the additional data paths as arguments to jenkins.sh like this: `jenkins.sh /data/arabidopsis/ /path/to/drosophila/ /path/to/human/`.

## Step 4: Results
The html-report containing the figures and table shown in the paper will be created in the `/home/graph_peak_caller/benchmarking/figures_tables/` directory. All data files, peaks etc will be in the `/home/graph_peak_caller/benchmarking/data/` directory.

--

NB: When running the `jenkins.sh` script, a lot of data files will be written to `/home/graph_peak_caller/benchmarking/data/`. If the process for some reason has to be stopped or is interrupted, and you have to start over again, it will often work just to run the command again, and the pipeline script will continue where it left of. However, if this seems to cause errors, you can always delete the whole contents of the data-directory and start over again.
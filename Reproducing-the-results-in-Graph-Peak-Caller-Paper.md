The results presented in the Graph Peak Caller Paper are produced through Jenkins, and are re-run every night. The latest experiment report is available [here](http://ivarg.ddns.net:8080/job/graph_peak_caller_benchmarks/HTML_Report/).

If you wish to re-run these experiments yourself. If running the Human experiments, you should have a system with at least 100 GB of RAM. If only running the Drosophila Melanogaster experiments, a laptop should suffice.

Start by cloning this repository:

```
git clone https://github.com/uio-bmi/graph_peak_caller.git
```

We are running from the tests/benchmarking directory:
```
cd graph_peak_caller/tests/benchmarking
```

Collect the data for Drosophila Melanogaster and Human from these urls:
* Drosophila Melanogaster: https://hyperbrowser.uio.no/graph-peak-caller/static/graph_peak_caller_data/drosophila_melanogaster.tar.gz
* Human: https://hyperbrowser.uio.no/graph-peak-caller/static/graph_peak_caller_data/human.tar.gz

Make sure you have *vg* and *Fimo* installed and available in your path.

Now, reproducing the results can be done by running `./jenkins.sh` (from the tests/benchmarking) directory, but before doing that, edit line 3 and 4 of that file by changing the data directories to the directories where you extracted the data you downloaded.

Version 2.1.1.20160309 of Macs2 and version v1.6.0-506-gbf9b6f0 of vg was used to generate the results in the paper.


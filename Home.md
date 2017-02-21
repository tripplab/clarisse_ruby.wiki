# Clarisse

## Open source wrapper for massive Codeml execution

Clarisse is a wrapper for Codeml that makes phylogenetic analysis over a large number of organisms and genes easier for researchers. It has been developed at the <a href="http://langebio.cinvestav.mx/bmd/"> [Biomolecular Diversity Laboratory] (http://tripplab.com).

### Features

* Makes it easy to execute Codeml over a large number of sequence files
* Allows easy parallelization
* After running Codeml on a set of sequences, Clarisse can parse the results to dynamically generate new Codeml control files with new options and execute Codeml again with this new control file

### Publication

Clarisse is in the process of being published. If you find it useful and it helps to generate results in your publications, please cite [REF].

### License

The project has been released under the [General Public License version 3](http://www.gnu.org/copyleft/gpl.html">http://www.gnu.org/copyleft/gpl.html)

### Usage

Codeml is normally executed as `codeml config`, where _config_ is a control file that defines a series of configuration options, including the path to the _Phy_ file containing the sequences to be analyzed and the _Newak trees_ that will be used for the analysis. If this was data related to a certain _gene A_, all these files could be in the same directory and the organization should be as follows:

.

└── gene_A

    ├── config

    ├── sequence.phy

    └── tree.nwk

It would be easy in a case like that to simply change to directory _gene_A_ and execute `codeml` directly. On the other hand, if we want to run a similar analysis for hundreds of genes, it is not practical to run Codeml by hand on each directory.  Although it is possible to write a `bash` loop to handle the repeated execution, this is not easily achievable by every researcher.

Clarisse allows researchers to execute Codeml in a large number of sequence files. It assumes the files are organized in directories:

.

├── gene_001

│   └── sequence.phy

├── gene_002

│   └── sequence.phy

├── gene_003

│   └── sequence.phy


    ...

└── gene_999

    └── sequence.phy
      
Notice the structure above omits the _config_ and _tree.nwk_ files. That is because Clarisse is flexible about these and can copy or create the control file depending on the context of use. There are three main use cases for Clarisse: 

* generating control files dynamically; 
* replicating a single source control file in every directory; and 
* using an existing control file in every directory.

### Dynamic control file generation

add content...

### Source control file replication

add content...

### Using existing control files

add content...


## Examples

add content...


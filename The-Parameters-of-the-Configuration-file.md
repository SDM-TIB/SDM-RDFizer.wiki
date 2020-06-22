**Section [default]:**
* main_directory: The directory where the data sources and mapping are located.

**Section [datasets]:**
* number_of_datasets: How many datasets will be converted to a knowledge graph.
* output_folder: The location where the output file will be generated.
* all_in_one_file: When multiple data sources are converted, each dataset will have its own output file. This option allows the user to choose instead of having multiple output files to just have one output file.
* remove_duplicate: Remove duplicates from the knowledge graph.
* name: Name for the stats file, as well as, if the option all_in_one_file is "yes", then it will be the name of the output file.
*enrichment: When removing duplicates the RDFizer has two settings. When the option "yes" is chosen the RDFizer uses a hash table data structure that stores the generated triples (This option has the best possible performance). When the option "no" is chosen the RDFizer uses an array-based data structure to store the generated triples.
 
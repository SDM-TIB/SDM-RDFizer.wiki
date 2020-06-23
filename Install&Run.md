# Installing and Running the SDM-RDFizer 
The SDM-RDFizer can run by building a docker container or by installing the RDFfizer locally. 


## Accessing the SDM-RDFizer via a docker

Building docker container.
Note: All documents in the same folder of the Dockerfile will be copied to the container.

```
docker build -t rdfizer .
```

To run the application, you need to map your data volume to `/data` folder of the container where data, mappings and config files should be located:

```
docker run -d -p 4000:4000 -v /path/to/yourdata:/data rdfizer
```

Send a POST request with the configuration file to RDFizer the file

```
curl localhost:4000/graph_creation/data/your-config-file.ini
```

Get the results from container (if output folder is inside data folder, results are already in your host)

```
docker cp CONTAINER_ID:/app/path/to/output .
```

### Example of executing SDM-RDFizer in docker

Note: All documents in the same folder of the Dockerfile will be copied to the container.

```
docker build -t rdfizer .
docker run -d -p 4000:4000 -v /path/../SDM-RDFizer/example:/data rdfizer
curl http://localhost:4000/graph_creation/data/config.ini
ls /path/../SDM-RDFizer/example/output
```

## Running the SDM-RDFizer locally

```
pip install -r requeriments.txt
python3 rdfizer/run_rdfizer.py /path/to/config/FILE
```

# Parameters to Run the SDM-RDFizer
The SDM-RDFizer receives as input a configuration file that indicates the location of the RML triple maps and the output RDF knowledge graph. This file indicates the values of additional variables required during the process of RDF knowledge graph creation. 

**Section [default]:**
* main_directory: The directory where the data sources and mapping are located.

**Section [datasets]:**
* number_of_datasets: How many datasets will be converted to a knowledge graph.
* output_folder: The location where the output file will be generated.
* all_in_one_file: When multiple data sources are converted, each dataset will have its own output file. This option allows the user to choose instead of having multiple output files to just have one output file.
* remove_duplicate: Remove duplicates from the knowledge graph.
* name: Name for the stats file, as well as, if the option all_in_one_file is "yes", then it will be the name of the output file.
*enrichment: When removing duplicates the RDFizer has two settings. When the option "yes" is chosen the RDFizer uses a hash table data structure that stores the generated triples (This option has the best possible performance). When the option "no" is chosen the RDFizer uses an array-based data structure to store the generated triples.
* dbType: Indicates what type of database will be used. This can only be "mysql" or "postgres".

**Section [dataset1] or [dataset2] or ...:**
* name: Name of the output file.
* mapping: Location of the mapping.
* user: User for the database. (This option is only necessary if a MySQL or Postgres database is being used)
* password: Password for the database. (This option is only necessary if a MySQL or Postgres database is being used)
* host: Host for the database. (This option is only necessary if a MySQL or Postgres database is being used)
* port: Port for the database. (This option is only necessary if a MySQL database is being used)
* db: Postgres database is being used. (This option is only necessary if a Postgres database is being used)
 


## Examples of configurations

#### Example of a config file for accessing two CSV datasets integrating them in an unique RDF knowledge graph

This configuration file indicates that one RDF knowledge graphs will be created from the execution of the RDF triple maps
${default:main_directory}/mappingDataset1.ttl and  ${default:main_directory}/mappingDataset2.ttl. Duplicates are eliminated in the RDF knowledge graph.

```
[default]
main_directory: /path/to/datasets

[datasets]
number_of_datasets: 2
output_folder: ${default:main_directory}/graph
all_in_one_file: yes
remove_duplicate: yes
enrichment: yes
name: OutputRDFkg1

[dataset1]
mapping: ${default:main_directory}/mappingDataset1.ttl 

[dataset2]
mapping: ${default:main_directory}/mappingDataset2.ttl 
```

#### Example of a config file for accessing two CSV datasets with separated RDF knowledge graph creation

This configuration file indicates that two RDF knowledge graphs will be created from the execution of the RDF triple maps
${default:main_directory}/mappingDataset1.ttl and  ${default:main_directory}/mappingDataset2.ttl. Duplicates are eliminated in both RDF knowledge graphs.

```
[default]
main_directory: main_directory: /path/to/datasets

[datasets]
number_of_datasets: 2
output_folder: ${default:main_directory}/graph
all_in_one_file: no
remove_duplicate: yes
enrichment: yes

[dataset1]
name: OutputRDFkg1
mapping: ${default:main_directory}/mappingDataset1.ttl 

[dataset2]
name: OutputRDFkg2
mapping: ${default:main_directory}/mappingDataset2.ttl 
```

#### Example of a config file for accessing two datasets in MySQL
This configuration file indicates that two RDF knowledge graphs will be created from the execution of the RDF triple maps
${default:main_directory}/mappingDataset1.ttl and  ${default:main_directory}/mappingDataset2.ttl. Duplicates are eliminated in both RDF knowledge graphs. The following variables need to be defined for accessing each dataset from the database management system.


```
[default]
main_directory: /path/to/datasets

[datasets]
number_of_datasets: 2
output_folder: ${default:main_directory}/graph
all_in_one_file: no
remove_duplicate: yes
enrichment: yes
dbType: mysql


[dataset1]
user: root
password: 06012009mj
host: localhost
port: 3306
name: OutputRDFkg1
mapping: ${default:main_directory}/mappingDataset1.ttl

[dataset2]
user: root
password: 06012009mj
host: localhost
port: 3306
name: OutputRDFkg2
mapping: ${default:main_directory}/mappingDataset2.ttl

```

#### Example of a config file for accessing data in Postgres
This configuration file indicates that one RDF knowledge graph will be created from the execution of the RDF triple map
${default:main_directory}/mappingDataset1.ttl. Duplicates are eliminated from the RDF knowledge graph. The variable ```db``` indicates the database in Postgres that will be accessed. 

```
[default]
main_directory:  $HOME$/rml-test-cases/test-cases

[datasets]
number_of_datasets: 1
output_folder: ${default:main_directory}/graph
all_in_one_file: no
remove_duplicate: yes
enrichment: yes
dbType: postgres


[dataset1]
user: postgres
password: postgres
host: localhost
db: databaseInProgess 
name: OutputRDFkg
mapping: ${default:main_directory}/mappingDataset1.ttl 

```
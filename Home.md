# LDBC Social Network Benchmark

## Repositories

The repositories are tagged with [`snb`](https://github.com/search?q=topic%3Asnb+org%3Aldbc&type=Repositories).

### Specification and code

* [![Build Status](https://travis-ci.org/ldbc/ldbc_snb_docs.svg?branch=master)](https://travis-ci.org/ldbc/ldbc_snb_docs) [Specification](https://github.com/ldbc/ldbc_snb_docs) [[snapshot build repository](https://github.com/ldbc/ldbc_snb_docs_snapshot)] [[wiki](https://github.com/ldbc/ldbc_snb_docs/wiki/)]
* [![Build Status](https://travis-ci.org/ldbc/ldbc_snb_datagen.svg?branch=master)](https://travis-ci.org/ldbc/ldbc_snb_datagen) [Data and substitution parameter generator (DATAGEN)](https://github.com/ldbc/ldbc_snb_datagen) [[wiki](https://github.com/ldbc/ldbc_snb_datagen/wiki)] 
* [![Build Status](https://travis-ci.org/ldbc/ldbc_snb_driver.svg?branch=master)](https://travis-ci.org/ldbc/ldbc_snb_driver) [Driver (née Jeeves)](https://github.com/ldbc/ldbc_snb_driver) [[wiki](https://github.com/ldbc/ldbc_snb_driver/wiki)]
* [![Build Status](https://travis-ci.org/ldbc/ldbc_snb_implementations.svg?branch=master)](https://travis-ci.org/ldbc/ldbc_snb_implementations) [Implementations](https://github.com/ldbc/ldbc_snb_implementations) 

### Data sets

* [BI validation data sets](https://github.com/ldbc/ldbc_snb_bi_validation)
* [Interactive validation data set](https://github.com/ldbc/ldbc_snb_interactive_validation)

## How to add a new implementation

### Generating the data set and substitution parameters

Project: [DATAGEN](https://github.com/ldbc/ldbc_snb_datagen)

1. Select the appropriate [serializers](https://github.com/ldbc/ldbc_snb_datagen/wiki/Data-Output) and generate the dataset for scale factor 1 (SF1)
1. DATAGEN's [parameter generator component](https://github.com/ldbc/ldbc_snb_datagen/tree/master/paramgenerator) generates substitution parameters from a data set. This is automatically invoked when [executing DATAGEN](https://github.com/ldbc/ldbc_snb_datagen/wiki/Compilation_Execution).

### Implementing a workload

Project: [Driver](https://github.com/ldbc/ldbc_snb_driver)

1. Create a new Java project and add the driver as a dependency.
1. Import the dataset to your database.
1. Implement handlers for all operations.

The driver has two modes of operation:

1. `create_validation_parameters`: generates validation data sets from a database.
2. `validate_database`: validates a database against an existing validation data sets.

#### Generating the validation data set (optional)

Run the driver with an appropriate configuration file. For an example, see the [PostgreSQL](https://github.com/ldbc/ldbc_snb_bi_validation/blob/master/postgres/readwrite_postgres--ldbc_driver_config--validation_parameter_creation.properties)

1. Provide the directory of the substitution parameters
1. Provide the JAR file of an existing implementation (e.g. PostgreSQL)

Your validation set is created.

#### Validating a implementation

To perform this step, you should already have a validation data set. To get one, you can either generate it (see [step) or retrieve an existing one for your workload ([Interactive](https://github.com/ldbc/ldbc_snb_interactive_validation) or [BI](https://github.com/ldbc/ldbc_snb_bi_validation)).

Run the driver with an appropriate configuration file. For an example, see the [PostgreSQL](https://github.com/ldbc/ldbc_snb_bi_validation/blob/master/postgres/readwrite_postgres--ldbc_driver_config--db_validation.properties).

#### Running the workload

TODO
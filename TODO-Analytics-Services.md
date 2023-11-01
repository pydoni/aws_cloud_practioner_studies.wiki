# Analytics Services

***

## Athena

### What is Amazon Athena?
Amazon Athena is a serverless, interactive query service provided by Amazon Web Services (AWS). It allows you to analyze data stored in Amazon S3 using standard SQL without the need for complex data loading or transformation. Athena is based on the Presto open-source query engine and is designed for querying large datasets effortlessly.

### Key Features

* **Serverless Querying**: Athena is fully managed by AWS, eliminating the need to provision or manage infrastructure. You can focus on your queries rather than infrastructure.

* **SQL Query Support**: You can use familiar SQL to query data in S3, making it accessible to users with SQL expertise.

* **Schema-on-Read**: Athena supports schema-on-read, allowing you to apply a structure to your data at query time, rather than requiring upfront schema definitions.

* **Integration with S3**: Athena seamlessly integrates with Amazon S3, enabling you to query data directly from your S3 buckets.

* **Data Catalog**: You can use the AWS Glue Data Catalog or Athena's own data catalog to organize and manage metadata for your datasets.

### Applications

* **Ad-Hoc Data Analysis**: Data analysts and data scientists use Athena for ad-hoc querying and analysis of large datasets.

* **Log Analysis**: Athena is valuable for analyzing log files stored in S3 to gain insights into application and system behavior.

* **Business Intelligence**: It can be integrated with various business intelligence tools to create reports and dashboards.

* **Data Lake Management**: Athena is often used as part of a data lake architecture to provide SQL-based access to data.

### Related Services

* **Amazon S3**: Athena works directly with data stored in Amazon S3.

* **AWS Glue**: For data cataloging and ETL (Extract, Transform, Load) processes.

* **Amazon QuickSight**: For data visualization and business intelligence.

* **AWS Lambda**: Can be used to automate query execution or trigger it based on events.

### Pricing
Athena operates on a pay-per-query model, where you are charged based on the amount of data scanned by your queries. There are no upfront costs or commitments. A free tier is available, allowing for a limited amount of queries and data scanning each month.

***

## AWS Glue

### What is AWS Glue
AWS Glue is a managed ETL (Extract, Transform, Load) service provided by Amazon Web Services, designed to simplify the process of preparing and loading data for analytics.
AWS Glue automates the ETL process, making it easier to discover, catalog, clean, transform, and load data from various sources into data lakes and data warehouses. It provides a serverless, scalable environment for running ETL jobs.

### Key Features

* **Data Catalog**: AWS Glue maintains a centralized metadata catalog that tracks information about data sources, making it easier to discover and manage data.

* **ETL Automation**: It automatically generates ETL code in Python or Scala, reducing the need for manual coding.

* **Serverless Execution**: Glue offers a serverless environment, which eliminates the need to manage infrastructure and automatically scales to handle varying workloads.

* **Data Transformation**: It provides tools for data cleaning, transformation, and enrichment.

* **Workflow Orchestration**: Glue supports creating and scheduling ETL workflows.

### Applications
AWS Glue is used for various data-related tasks, such as data migration, data warehousing, data lake preparation, and data integration. It's particularly valuable for organizations looking to streamline data processing across diverse data sources.

### Related Services

* **Amazon S3**: Often used as a data lake for storing data that Glue can access.
* **Amazon Redshift and Athena**: Glue can prepare and transform data for these analytics services.
* **AWS Data Pipeline**: Offers additional data transformation and orchestration capabilities.
* **AWS Lambda**: Can be integrated with Glue for serverless data processing.

### Pricing
AWS Glue's pricing includes data catalog costs and ETL job execution costs. Data catalog expenses depend on the number of databases, tables, and partitions you use. ETL job execution costs are based on the number of DPUs (Data Processing Units) and the duration of job runs. DPUs are billed per second, and you can adjust their count based on your performance needs. 


***

## Redshift



## Amazon QuickSight


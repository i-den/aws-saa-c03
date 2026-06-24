# AWS Glue

AWS Glue

- The Crawler (The Detective): You point this at your raw S3 bucket. It "crawls" the files, figures out the format (JSON, CSV, Parquet), and guesses the schema (e.g., "This column is a Date, this one is an Integer").
- The Data Catalog (The Library): This is a central repository that stores the "definitions" of your data. It doesn't hold the data—it holds the metadata.
- The ETL Job (The Workhorse): This is where the actual "doing" happens. It generates code (Python or Scala) to transform your data—like changing a timestamp format or flattening a nested JSON—and writes the result to your target S3 bucket.


Managed ETL (Extract, Transform, Load) service

Useful to convert data into analytics-friendly format

Glue Data Catalog:

- central metadata repository for all data assets, regardless of where they are stored
- used by Athena, Redshift Spectrum, EMR

Glue Job Bookmarks:

- prevent reprocessing of old data

Glue Elastic Views:

- combine and replicate data across multiple databases and data stores using materialized views
- no custom code
- leverage a Virtual Table

Glue DataBrew:

- DataBrew is a no-code, visual data preparation tool. It feels like a high-powered, cloud-based version of Microsoft Excel.
- Target Audience: Data Analysts and Business Users who don't know how to code in Python or Scala.
- clean and normalize data using pre-built transformations

Glue Studio:

- Glue Studio is a visual interface for ETL Developers to build complex data pipelines. It’s a GUI sitting on top of the powerful Glue Spark engine
- Target Audience: Data Engineers who want to build pipelines visually but might still want to tweak the underlying code.
- The "Job" Concept: You draw a flowchart (Source → Transform → Target). Glue Studio automatically generates the Python/Scala code for you in the background.
- visual interface to create, run, and monitor ETL jobs

Glue Streaming ETL:

- built on Apache Spark Structured Streaming
- process streaming data in real-time from Kinesis Data Streams and Kafka

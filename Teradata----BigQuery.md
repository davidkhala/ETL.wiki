https://resources.pythian.com/hubfs/White-Papers/Migrate-Teradata-to-Google-BigQuery.pdf

# pre-migration considerations
- In BigQuery there is no direct equivalent for Teradata `Set Table`. We recommend data from all tables be deduplicated on fetch
- there are some data type differences between Teradata and BigQuery
  - Generally, the most defensive data type is used by default to be loaded on to BigQuery. 
  - In case a need to preserve to a compatible type, do some additional massaging to the data in BigQuery (T in ETL)

# Details of the migration phase
export data from the source system into a flat file and then loading it into BigQuery
- Use BigQuery Data Transfer Service
 

# Best practices
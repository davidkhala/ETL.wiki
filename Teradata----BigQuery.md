https://resources.pythian.com/hubfs/White-Papers/Migrate-Teradata-to-Google-BigQuery.pdf

# pre-migration considerations
- In BigQuery there is no direct equivalent for Teradata `Set Table`. We recommend data from all tables be deduplicated on fetch

# Details of the migration phase
export data from the source system into a flat file and then loading it into BigQuery
- Use BigQuery Data Transfer Service
 

# Best practices
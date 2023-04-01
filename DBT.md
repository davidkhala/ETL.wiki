https://discourse.getdbt.com/t/could-dbt-be-used-to-migrate-data-between-operational-databases/296/3
- In short, dbt is not an ETL tool, it is not designed to move data between sources and targets, rather it expects your data to already be in your warehouse.
- Clearly DBT is not a data replication tool and is meant to operate only within one database platform.
- In the end, could we think of DBT as a functional way of processing data, of model as a function F(M, M’, M’’…) -> M’’’ generating one new model from preceeding ones on the DAG ?
 
https://discourse.getdbt.com/t/could-dbt-be-used-to-migrate-data-between-operational-databases/296/3
- In short, dbt is not an ETL tool, it is not designed to move data between sources and targets, rather it expects your data to already be in your warehouse.
- Clearly DBT is not a data replication tool and is meant to operate only within one database platform.
- In the end, could we think of DBT as a functional way of processing data, of model as a function F(M, M’, M’’…) -> M’’’ generating one new model from preceeding ones on the DAG ?

# Don't write DML
[Why can't I just write DML in my transformations?](https://docs.getdbt.com/faqs/project/why-not-write-dml)
- What happens if the [table](https://docs.getdbt.com/terms/table) already exists? Or this table already exists as a [view](https://docs.getdbt.com/terms/view), but now I want it to be a table?
- What if the schema already exists? Or, should I check if the schema already exists?
- How do I replace a model atomically (such that there's no down-time for someone querying the table)
- What if I want to parameterize my schema so I can run these transformations in a development environment?
- What order do I need to run these statements in? If I run a cascade does it break other things?

# DBT Resource


## [dbt snapshot](https://docs.getdbt.com/docs/build/snapshots)
DBT snapshot records changes to a mutable table over time, as a compensation in case 
- the model will have 2 new columns `dbt_valid_from` and `dbt_valid_to`

Blogs
- [using-dynamic-schemas](https://discourse.getdbt.com/t/using-dynamic-schemas-for-snapshots/1070)
- [slowly-changing-dimension with DBT](https://servian.dev/modelling-type-1-2-slowly-changing-dimensions-with-dbt-1b80078f290a) 
### Use case
- source data systems are not built to store historical data
- DBT snapshots are only useful if you run them frequently
- You need a data enrichment in ouput model. 
- Type-2 Slowly Changing Dimension

## [dbt seed](https://docs.getdbt.com/docs/build/seeds)

### Use case
When
- Dimension table: A list of mappings of country codes to country names
- A list of test emails to exclude from analysis
- A list of employee account IDs

When not
- Loading raw data that has been exported to CSVs
- Any kind of production data containing sensitive information. For example personal identifiable information (PII) and passwords.

# [dbt test](https://docs.getdbt.com/docs/build/tests)
Tests are assertions you make in dbt project. When you run `dbt test`, dbt will tell you if each test in your project passes or fails.
- [Use test in yaml config](https://docs.getdbt.com/reference/resource-properties/tests)
  - in `model`, `source`, `seed` and `snapshot` resource
## generic tests 
### built-in generic tests
Also known as Out-of-the-box tests. There are only 4 types of built-in generic test
- `not_null`
- `unique`
- `accepted_values`
- `relationships`: ensure referential integrity
  - This test validates that all of the records in a child table have a corresponding record in a parent table.

# DBT cloud
- [Demos with Experts(2023)](https://www.getdbt.com/resources/dbt-cloud-demos-with-experts-recordings/?utm_campaign=fy-2024_biweekly-demos_aw&utm_medium=email&_hsmi=251379977&_hsenc=p2ANqtz-8085VmeI-UEHndfI_FMCZt_SNBckmeJizn9y1mePNC7n2CRppLq7Y-WpXTA1y2byVXoqpQ4hN7kmvnH-GdcQTTMOKIUQ&utm_source=hs-email)

# Ecosystem
- [Library to convert DBT manifest metadata to Airflow tasks](https://github.com/getindata/dbt-airflow-factory)
- [CLI for data pipeline](https://github.com/getindata/data-pipelines-cli/)


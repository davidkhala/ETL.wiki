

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

## [dbt seed](https://github.com/davidkhala/ETL/blob/main/dbt/seed.md)

### Use case
When
- Dimension table: A list of mappings of country codes to country names
- A list of test emails to exclude from analysis
- A list of employee account IDs

When not
- Loading raw data that has been exported to CSVs
- Any kind of production data containing sensitive information. For example personal identifiable information (PII) and passwords.

# [dbt test](https://github.com/davidkhala/ETL/blob/main/dbt/test.md)


# DBT cloud
- [Demos with Experts(2023)](https://www.getdbt.com/resources/dbt-cloud-demos-with-experts-recordings/?utm_campaign=fy-2024_biweekly-demos_aw&utm_medium=email&_hsmi=251379977&_hsenc=p2ANqtz-8085VmeI-UEHndfI_FMCZt_SNBckmeJizn9y1mePNC7n2CRppLq7Y-WpXTA1y2byVXoqpQ4hN7kmvnH-GdcQTTMOKIUQ&utm_source=hs-email)

# Ecosystem
- [Library to convert DBT manifest metadata to Airflow tasks](https://github.com/getindata/dbt-airflow-factory)
- [CLI for data pipeline](https://github.com/getindata/data-pipelines-cli/)

# Other refs
- [using-wildcard-source-tables](https://towardsdatascience.com/combine-dbt-models-into-a-single-target-table-9873679ffd9b)

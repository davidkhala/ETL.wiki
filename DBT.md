# [dbt Source](https://docs.getdbt.com/docs/build/sources)
Sources specifies and describes the data loaded into your warehouse by your Extract and Load tools

# Common Table Expression (CTE)
- A temporary result set available for use until the end of SQL script execution. 
- You can think of a CTE as a separate, smaller query within the larger query you’re building up.
  - like making a temporary [view](https://docs.getdbt.com/terms/view) that you can access throughout the rest of the query you are writing.
- Using the `with` keyword at the top of a query allows us to use CTEs in our code.
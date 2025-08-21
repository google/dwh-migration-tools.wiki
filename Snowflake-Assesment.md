## Overview

This section explains how to extract the necessary information for running Assessment with Snowflake.

## DWH Dumper

The extraction is done using the DWH Dumper tool which is a part of this project. To obtain the tool, download the ZIP from [Releases](https://github.com/google/dwh-migration-tools/releases/).

## Lite Extraction

This guide covers the simplest case of using DWH Dumper for Snowflake.

Data will be collected using the `snowflake-lite` connector. This is a standalone connector, meaning that no other connector needs to be used with it.

### Guide steps

1. Start with the following command template (copy it into an editor):

```
EXECUTABLE \
    --assessment \
    --connector snowflake-lite \
    --host HOST_NAME \
    --user USER_NAME \
    --role ROLE_NAME \
    --warehouse WAREHOUSE \
    --private-key-file PRIVATE_KEY_PATH \
    --private-key-password PRIVATE_KEY_PASSWORD
```
2. Provide the values:

  * `EXECUTABLE` - the path to your `dwh-migration-dumper-starter` executable.

  * `HOST_NAME` - the host name of your Snowflake instance. You can find this information in your Snowflake Account dashboard. It should be of the form “<account_name>.<region_id>.snowflakecomputing.com”.

  * `USER_NAME` - username used for database connection. The specified user must have the “IMPORTED PRIVILEGES” access to the SNOWFLAKE database. You can refer to [Snowflake Documentation](https://docs.snowflake.com/en/sql-reference/account-usage#enabling-the-snowflake-database-usage-for-other-roles) for how to obtain access.

  * `ROLE_NAME` - (Optional) the user role when running the dwh-migration-dumper tool—for example, ACCOUNTADMIN.

  * `WAREHOUSE` - The warehouse used to run extraction. If you have multiple virtual warehouses, you can specify any of them. As long as you run the tool as ACCOUNTADMIN or a role with “IMPORTED PRIVILEGES” on SNOWFLAKE database, you will get information from all the warehouses.

  * `PRIVATE_KEY_PATH` - The path to the RSA private key used for authentication.

  * `PRIVATE_KEY_PASSWORD` - The password that was used when creating the RSA private key. It is required only if the private key is encrypted.

3. Run the command. When it completes, this scenario is done and you will have successfully extracted data using the `snowflake-lite` connector.

## Metadata

This is an alternative to the basic extraction of `snowflake-lite`. The connector used is `snowflake`. Because the `snowflake` connector is not standalone, it needs to be combined with query logs to obtain all necessary data.

## Query Logs
Since we used the `snowflake` connector, time series data was not extracted. We need to run DWH Dumper again, which will extract the time series data together with query logs.

The connector to use for query logs and time series data is `snowflake-logs`. The command looks like this:

```
EXECUTABLE \
    --assessment \
    --connector snowflake-logs \
    --host HOST_NAME \
    --user USER_NAME \
    --role ROLE_NAME \
    --warehouse WAREHOUSE \
    --query-log-start STARTING_DATE \
    --query-log-end ENDING_DATE \
    --private-key-file PRIVATE_KEY_PATH \
    --private-key-password PRIVATE_KEY_PASSWORD
```

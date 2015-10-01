This plugin will check the sorting time per transaction between the last two calls. It is based on the book:[IBM DB2 9.7 Advanced Administration Cookbook](https://www.packtpub.com/sites/default/files/3326EN-Chapter-12-Monitoring.pdf) by Adrian Neagu and Robert Pelletier.

This plugin will take the quantity of all time expended in sorts and divide them by the quantity of commits. The values are taken from two consecutive plugin calls from Nagios.

Those are the used values from the snapdb table:

    SELECT
     DBPARTITIONNUM,
     TOTAL_SORT_TIME,
     COMMIT_SQL_STMTS
    FROM SYSIBMADM.SNAPDB;

Then, the reads are stored in two type of variables: current and previous, and then the operation that calculates the average is:

    average = (this.totalSorts - this.prevTotalSorts)
              / (this.commitSQLstmts - this.prevComSQLstmts);

# Requisites

This script uses the `SNAPDB` administrative view, and it is required to have the necessary rights to call it. Please visit the [KnowledgeCenter](http://www-01.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.sql.rtn.doc/doc/r0056479.html?cp=SSEPGG_10.5.0%2F3-6-1-4-43&lang=en) for more information.

    db2 grant select on table SYSIBMADM.SNAPDB to user db2inst1
    db2 grant execute on function SYSPROC.ENV_GET_PROD_INFO to user db2inst1
    db2 grant select on table SYSIBMADM.ENV_INST_INFO to user db2inst1

OR

    db2 grant dataaccess on database to user db2inst1

OR

    db2 grant dbadm on database to user db2inst1

Depending on the given authorization, the user will need the `CONNECT` authority:

    db2 grant connect on database to user db2inst1

# Configuration

## JNRPE

As the other plugins in db2-jnrpe, the Nagios configuration is done in the `jnrpe.ini` file, where the JNRPE server is installed. It is just necessary to add a line for each server in the `commands` section, with all parameters to connect to the database:

    check_sorting_time_per_transaction_sample : check_sorting_time_per_transaction -h localhost -p 50000 -d sample -u db2inst1 -P db2inst1

## Nagios

Once the JNRPE configuration is done, it can be configured in Nagios, but before it can be tested with:

    jcheck_nrpe -H localhost -c check_sorting_time_per_transaction_sample -n

If the plugin answer correctly, it can be configured in Nagios.

# Usage

The first time the plugin is executed in a database, it will not return values but the UNKNOWN state because there is not a comparison point. The following call, it will return the right values.

When you use the interactive mode of JNRPE, you can see this behavior like this:

    ./jnrpe -c ../etc/jnrpe.ini -i
    JNRPE> check_sorting_time_per_tranaction_sample
    Check_Sorting_Time_Per_Transaction : UNKNOWN - Not enough values have been gathered: First snapshot has not been read
    JNRPE> check_sorting_time_per_tranaction_sample
    Check_Sorting_Time_Per_Transaction : OK - The average sorting time is 0,0 (0/0)|Avg_sort_time=0,000000;15:;20:
 
# Performance data

This is an example of the performance data:

![Average sorting time](https://raw.githubusercontent.com/angoca/db2-jnrpe/gh-pages/images/Sample-DB2_jnrpe-Sorting-time-per-transaction.png)

# Queries

These are the queries this script executes:

    SELECT PROD_RELEASE FROM TABLE(SYSPROC.ENV_GET_PROD_INFO())
    
    SELECT DBPARTITIONNUM, COMMIT_SQL_STMTS, SELECT_SQL_STMTS, UID_SQL_STMTS, 
      POOL_DATA_P_READS, POOL_INDEX_P_READS, POOL_TEMP_DATA_P_READS,
      POOL_TEMP_INDEX_P_READS, TOTAL_SORT_TIME, TOTAL_SORTS
    FROM SYSIBMADM.SNAPDB
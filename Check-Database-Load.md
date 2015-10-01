This plugin will check the database load between the last two calls. This plugin was based on the book [IBM DB2 9.7 Advanced Administration Cookbook](https://www.packtpub.com/sites/default/files/3326EN-Chapter-12-Monitoring.pdf) by Adrian Neagu and Robert Pelletier.

The plugin will retrieve the quantity of commits, selects and UIDs (Updates, inserts and deletes, or modifications as called in the code). The following values are retrieved from the snapdb table:

    SELECT
     COMMIT_SQL_STMTS,
     SELECT_SQL_STMTS,
     UID_SQL_STMTS
    FROM SYSIBMADM.SNAPDB;

These values are stored in two types of variables in order to retrieve the values between two calls: current and previous.

# Requisites

This script uses the `SNAPDB` administrative view, and it is required to have the necessary rights to call it. Please visit the [KnowledgeCenter](http://www-01.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.sql.rtn.doc/doc/r0056479.html?cp=SSEPGG_10.5.0%2F3-6-1-4-43&lang=en) for more information.

    db2 grant select on table SYSIBMADM.SNAPDB to user db2inst1
    db2 grant execute on function SYSPROC.ENV_GET_PROD_INFO to user db2inst1
    db2 grant select on table SYSIBMADM.ENV_INST_INFO to user db2inst1
    db2 grant execute on package NULLID.SQLC2H23 to user db2inst1

OR

    db2 grant dataaccess on database to user db2inst1

OR

    db2 grant dbadm on database to user db2inst1

Depending on the given authorization, the user will need the `CONNECT` authority:

    db2 grant connect on database to user db2inst1

# Configuration

## JNRPE

As the other plugins in db2-jnrpe, the Nagios configuration is done in the `jnrpe.ini` file, where the JNRPE server is installed. It is just necessary to add a line for each server in the `commands` section, with all parameters to connect to the database:

    check_database_load_local_sample : check_database_load -h localhost -p 50000 -d sample -u db2inst1 -P db2inst1

OR you can create a macro where you pass the values

    check_database_load : check_database_load -h $ARG1$ -p $ARG2$ -d $ARG3$ -u $ARG4$ -P $ARG5$ -w 5000: -c 8000:

## Nagios

Once the JNRPE configuration is done, it can be configured in Nagios, but before it can be tested with:

    jcheck_nrpe -H localhost -c check_database_load_local_sample  -n

If you create a macro, you will need to pass the required values.

Once the plugin answers correctly, it can be configured in Nagios.

# Usage

The first two times the plugin is executed in a database, it will not return values but the UNKNOWN state because there is not a comparison point. In the following calls, it will return the right values because the plugin has the two required values to perform the comparison.

When you use the interactive mode of JNRPE, you can see this behavior like this:

    ./jnrpe -c ../etc/jnrpe.ini -i
    JNRPE> check_database_load_local_sample
    check_database_load : UNKNOWN - Not enough values have been gathered: First snapshot has not been read
    JNRPE> check_database_load_local_sample
    Check_Database_Load : UNKNOWN - Not enough values have been gathered: Second snapshot has not been read
    JNRPE> check_database_load_local_sample
    Check_Database_Load : OK - The UID load is 0.0(0UID). The Select load is 1.0(6S). The Commit load is 1.0(5C). Last refresh 3s|uidLoad=0,000000;300:;500: selects Load=1,000000;300:;500: commitsLoad=1,000000;300:;500:

**NOTE**

The first read will throw values not gathered, because it is the first time. The second time, the plugin will not have a comparison value, because there are not previous values, and the collected ones correspond to the values since the database was started. The third one, the plugin will have a comparison point and it will return the difference between the last check.

When the database is recycled, the previous values are not longer valid, and the plugin will return the values since the database was restarted. Values after the previous check and when the database was down are unknown.

# Performance data

With the values returned by the plugin, it is easy to identify times when the database has a high load or a low load. You can identify batch processes that are killing the performance, or times when there are many users performing modifications.

This is an example of the performance data:

![Database load](https://raw.githubusercontent.com/angoca/db2-jnrpe/gh-pages/images/Sample-DB2_jnrpe-Database-load.png)

You can see there is a pick around 9 am. Before that, the database was not used a lot, and the rest of the day, there were around 50 operations (commit, selects, uids) per seconds in average.

# Queries

These are the queries this script executes:

    SELECT DBPARTITIONNUM, COMMIT_SQL_STMTS, SELECT_SQL_STMTS, UID_SQL_STMTS, 
      POOL_DATA_P_READS, POOL_INDEX_P_READS, POOL_TEMP_DATA_P_READS,
      POOL_TEMP_INDEX_P_READS, TOTAL_SORT_TIME, TOTAL_SORTS
    FROM SYSIBMADM.SNAPDB
    
    SELECT PROD_RELEASE FROM TABLE(SYSPROC.ENV_GET_PROD_INFO())

    SELECT BP_NAME, POOL_DATA_L_READS + POOL_TEMP_DATA_L_READS
      + POOL_XDA_L_READS + POOL_TEMP_XDA_L_READS
      + POOL_INDEX_L_READS + POOL_TEMP_INDEX_L_READS AS LOGICAL_READS,
      POOL_DATA_P_READS + POOL_TEMP_DATA_P_READS + POOL_INDEX_P_READS + POOL_TEMP_INDEX_P_READS
      + POOL_XDA_P_READS + POOL_TEMP_XDA_P_READS AS PHYSICAL_READS, MEMBER 
    FROM TABLE(MON_GET_BUFFERPOOL('', -2)) AS METRICS 
    WHERE BP_NAME NOT LIKE 'IBMSYSTEMBP%' 
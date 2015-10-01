This plugin calculates the average of physical IO activity per transaction. It is based on the book:[IBM DB2 9.7 Advanced Administration Cookbook](https://www.packtpub.com/sites/default/files/3326EN-Chapter-12-Monitoring.pdf) by Adrian Neagu and Robert Pelletier.

This plugin will take the quantity of all physical reads and divide them by the quantity of commits. The values are taken from two consecutive plugin calls from Nagios.

Those are the used values from the snapdb table:

    SELECT
     DBPARTITIONNUM,
     POOL_DATA_P_READS,
     POOL_INDEX_P_READS,
     POOL_TEMP_DATA_P_READS,
     POOL_TEMP_INDEX_P_READS,
     COMMIT_SQL_STMTS
    FROM SYSIBMADM.SNAPDB;

Then, the reads are stored in two type of variables: current and previous, and then the operation that calculates the average is:

    average = (this.bpData - this.previousBpData + this.bpIndex
            - this.previousBpIndex + this.bpTempData
            - this.previousBpTempData + this.bpTempIndex
            - this.previousBpTempIndex) / (this.commitSQLstmts
            - this.previousCommitSQLstmts);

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

As the other plugins in db2-jnrpe, the Nagios configuration is done in the jnrpe.ini file, where the JNRPE server is installed. It is just necessary to add a line for each server in the `commands` section, with all parameters to connect to the database:

    check_physical_io_per_trans_sample : check_physical_io_per_trans -h localhost -p 50000 -d sample -u db2inst1 -P db2inst1

Or change the configuration to allow parameters and just define a line with variables:

    check_physical_io_per_trans : check_physical_io_per_trans -h $ARG1$ -p $ARG2$ -d $ARG3$ -u $ARG4$ -P $ARG5$

## Nagios

Once the JNRPE configuration is done, it can be configured in Nagios, but before it can be tested with:

    jcheck_nrpe -H localhost -c check_physical_io_per_trans_sample  -n

If you create a macro, you will need to pass the required values.

Once the plugin answers correctly, it can be configured in Nagios.

# Usage

The first two times the plugin is executed in a database, it will not return values but the UNKNOWN state because there is not a comparison point. In the following calls, it will return the right values.

When you use the interactive mode of JNRPE, you can see this behavior like this:

    ./jnrpe -c ../etc/jnrpe.ini -i
    JNRPE> check_physical_io_per_trans
    check_physical_io_per_trans : UNKNOWN - Not enough values have been gathered: First snapshot has not been read
    JNRPE> check_physical_io_per_trans
    check_physical_io_per_trans : UNKNOWN - Not enough values have been gathered: Second snapshot has not been read
    JNRPE> check_physical_io_per_trans
    Check_Physical_IO_Per_Transaction : OK - The average of physical I/O activity per committed transaction is 0.0(0/3)|IOperTrans=0,000000;15:;20:

NOTE

The first read will throw values not gathered, because it is the first time. The second time, the plugin will not have a comparison value, because there are not previous values, and the collected ones correspond to the values since the database was started. The third one, the plugin will have a comparison point and it will return the difference between the last check.

When the database is recycled, the previous values are not longer valid, and the plugin will return the values since the database was restarted. Values after the previous check and when the database was down are unknown.

# Performance data

With the performance output, you can identify when the database is working more by using the disc more frequently. This allows to distribute your batch jobs in order to reduce the bottlenecks.

This is an example of the performance data:

![IO per transaction](https://raw.githubusercontent.com/angoca/db2-jnrpe/gh-pages/images/Sample-DB2_jnrpe-IO-per-transaction.png)

In the previous graph, it is possible to identify a high IO usage between midnight and 6 pm. It means, there are a lot of batch processes running.

# Queries

These are the queries this script executes:

    SELECT PROD_RELEASE FROM TABLE(SYSPROC.ENV_GET_PROD_INFO())

    SELECT DBPARTITIONNUM, COMMIT_SQL_STMTS, SELECT_SQL_STMTS, UID_SQL_STMTS, 
      POOL_DATA_P_READS, POOL_INDEX_P_READS, POOL_TEMP_DATA_P_READS,
      POOL_TEMP_INDEX_P_READS, TOTAL_SORT_TIME, TOTAL_SORTS
    FROM SYSIBMADM.SNAPDB
These are the detailed steps to run the DB2 plugins with JNRPE.

# Prerequisites

In order to run db2-jnrpe, it is necessary to have a supported Java version. The DB2 driver is mainly supported with Java 6 and Java 7. Java 8 is not still supported. In contrast, other older versions are still supported. For more information, please check the [KnowledgeCenter](http://www-01.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.qb.server.doc/doc/r0011932.html?cp=SSEPGG_10.5.0%2F2-0-1-1&lang=en)

According to the previous requirement, the other Java libraries need to run in the same version as the DB2 driver.

# Download

* Download and install JNRPE server from www.jnrpe.it. The official binary files are published at http://sourceforge.net/projects/jnrpe/files/jnrpe/
 * From the `Files` section, in the jnrpe project site at SourceForge, choose the most recent stable version.
![Download db2-jnrpe](https://angoca.github.io/db2-jnrpe/images/down-jnrpe-1.PNG)
 * Once the most version has been selected, download the `bin` file (`tar.gz` for Linux).
![Download db2-jnrpe](https://angoca.github.io/db2-jnrpe/images/down-jnrpe-2.PNG)
 * Once downloaded, you just need to extract the files. Let's suppose you extracted at `/opt/jnrpe/`

    `tar -zxf jnrpe-server-2.0.4-bin.tar.gz`

 * The final directory for the 2.0.4 version where the binaries are stored is:

    `/opt/jnrpe/jnrpe-server-2.0.4`

If you installed JNRPE with the Jar file, the default install directory is at: `/usr/local/JNRPE`

* Download a release of this project from https://github.com/angoca/db2-jnrpe/releases.
![Download db2-jnrpe](https://angoca.github.io/db2-jnrpe/images/down-db2-jnrpe.PNG)

* Download the required libraries
 * Hikari CP for Java 6 and 7
  * Site: https://github.com/brettwooldridge/HikariCP
  * **Files**: http://mvnrepository.com/artifact/com.zaxxer/HikariCP-java6
   * From Maven central repository, choose the most recent version:
![Download db2-jnrpe](https://angoca.github.io/db2-jnrpe/images/down-hikari-1.PNG)
   * Once there, download the bundle (jar).
![Download db2-jnrpe](https://angoca.github.io/db2-jnrpe/images/down-hikari-2.PNG)
 * JavaAssist (Hikari CP dependency)
  * Site: http://www.csg.ci.i.u-tokyo.ac.jp/~chiba/javassist/
  * **Files**: https://github.com/jboss-javassist/javassist/releases
![Download db2-jnrpe](https://angoca.github.io/db2-jnrpe/images/down-javaassist.PNG)

# Installation

* Create a directory for the DB2 plugins in JNRPE. Let's call it db2.

    `/opt/jnrpe/jnrpe-server-X.X.X/plugins/db2`

If you installed JNRPE with the Jar file, the default install directory is at: `/usr/local/JNRPE`

* Copy all the downloaded jars into the previously created db2 directory: `HikariCP` and `db2-jnrpe`.
* Copy the DB2 driver in the same directory. It is normally in the following directory and it is called `db2jcc4.jar`:

    `/opt/ibm/db2/v10.5/java`

* Check the plugin and its libraries are correctly installed by running `jnrpe` interactively:

    `/opt/jnrpe/jnrpe-server-X.X.X/bin/jnrpe -c /opt/jnrpe/jnrpe-server-X.X.X/etc/jnrpe.ini -i`

* Once in the console, type `help` to see if the plugin was loaded.

Help command:

    JNRPE> help
    Available commands are : 
      * command:check_test
      * exit
      * help
      * plugin:check_average_sorting_time
      * plugin:check_bufferpool_hit_ratio
      * plugin:check_database_load
      * plugin:check_physical_io_per_trans
      * plugin:check_sorting_time_per_transaction
    JNRPE>

* If you see the DB2 plugins, in this case plugin:check_bufferpool_hit_ratio, it means the jar was successfully loaded.
* Now, it is necessary to check if it work correctly. Just call it with the right parameters. You can get help about the plugin and its parameters by calling the help.

Plugin command:

    JNRPE> help plugin:check_bufferpool_hit_ratio
    Command Line: 
      plugin:check_bufferpool_hit_ratio[-h <Hostname/IP> -p <PortNumber> -d <DatabaseName> -u <Username> -P <Password> -w <Threshold> -c <Threshold> -b <BufferpooNamel> -T <Threshold> -M]                                                                                                                               
    Usage:
      -h|-p|-d|-u|-P|-w|-c|-b|-T|-M                                                                                                               
        -h (--hostname) Hostname/IP         Hostname where the database resides                                                                   
        -p (--port) PortNumber              Port number of the instance                                                                           
        -d (--database) DatabaseName        Name of the database                                                                                  
        -u (--username) Username            Username to connect to the database                                                                   
        -P (--password) Password            Password                                                                                              
        -w (--warning) Threshold            The warning threshold                                                                                 
        -c (--critical) Threshold           The critical threshold                                                                                
        -b (--bufferpool) BufferpooNamel    Name of the bufferpool to check                                                                       
        -T (--threshold) Threshold          Configure a threshold. Format :                                                                       
                                            metric={metric},ok={range},warn={range},crit={range},unit={unit},prefix={SI prefix}                   
        -M (--metadata)                     Metadata of the cached values                                                                         

    JNRPE> 

* Let's test it with the sample database in the local server. You probably need to change that for your own database:

    `JNRPE> plugin:check_bufferpool_hit_ratio-h localhost -p 50000 -d sample -u db2inst1 -P db2inst1`

If the plugin answer something correct, it means it is ready to be used. For this particular plugin, at the first call the plugin will not retrieve values because it does not have a comparison point. It is necessary to call it twice in order to get a good answer from the plugin:

First execution of the plugin:

    JNRPE> plugin:check_bufferpool_hit_ratio -h localhost -p 50000 -d sample -u db2inst1 -P db2inst1
    Check_Bufferpool_Hit_Ratio : UNKNOWN - Values have not been gathered

The following call to the plugin will retrieve the right values.
* Exit from the interactive mode (`exit`).

# Configuration

* Once the plugin was tested, you can configure the plugins with a macro in the `ini` file.
  * `/opt/jnrpe/jnrpe-server-X.X.X/etc/jnrpe.ini`
  * It is necessary to follow the guidelines of JNRPE to define these macros.
    * Macro name, colon, plugin name with its parameters and arguments

    `BP_HIT_RATIO_SAMPLE : CHECK_BUFFER_POOL_HIT_RATIO -h localhost -p 50000 -d sample -u db2inst1 -P db2inst1`

* Execute the interactive mode again, and type help. You will see the new macro.

Help command.

    JNRPE> help
    Available commands are : 
      * command:check_test
      * command:BP_HIT_RATIO_SAMPLE
      * exit
      * help
      * plugin:CHECK_BUFFER_POOL_HIT_RATIO

* You can check the parameters of a macro by calling help followed by the command name.

Help command for a macro:

    JNRPE> help command:check_bufferpool_hit_ratio
    Command Line : command:check_bufferpool_hit_ratio -h localhost -p 50000 -d sample -u db2inst1 -P db2inst1

* If that it correct, call the macro.

Macro execution:

    JNRPE> command:check_bufferpool_hit_ratio
    CHECK_BUFFER_POOL_HIT_RATIO : UNKNOWN - Values have not been gathered

* DB2 Plugin is working and you need to execute JNRPE to test Nagios can reach it. If JNRPE is already running, then the values will be reloaded automatically.

    `/opt/jnrpe/bin/jnrpe -c /opt/jnrpe/etc/jnrpe.ini`

* You can use jcheck_nrpe to test the plugins can be executed via NRPE.

    `check_nrpe -H localhost -c check_bufferpool_hit_ratio -n`

If you get the right output, the JNRPE server is working. You just need to configure Nagios to add the plugin as service.

Service definition:

    define service{
        host_name               db2server
        service_description     Bufferpool Hit Ratio for Sample db
        check_command           check_nrpe_1arg_nossl!check_bufferpool_hit_ratio
        use                     generic-service
    }

* Finally, restart the Nagios server, and you will see the new service.

The db2 drivers are not freely available. They have to be retrieved by one of the DB2 clients / products. They are presents in the different editions of the DB2 server (AESE, ESE, AWSE, WSE, Personal, Express, Express-c) and in different clients (Data server client, Runtime data server client, JDBC client)

# Other ways to make it run

## Bundle

As part of the release, there is a bundle that includes almost all necessary libraries. You can download it, and just add the DB2 JDBC driver. This IBM driver cannot be included in the bundle because of the license.

You download it from [releases](https://github.com/angoca/db2-jnrpe/releases):
![Download db2-jnrpe](https://angoca.github.io/db2-jnrpe/images/down-db2-jnrpe-bundle.PNG)
And then just extract it.

## Maven

 * You can build your own release from the sources via Maven (`git clone`). The following command will generate the necessary jar file.

    `mvn package`
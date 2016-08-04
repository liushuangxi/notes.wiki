* ### 3.1 Connecting to and Disconnecting from the Server
<pre>
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/tmp/mysql.sock' (2) 
it means that the MySQL server daemon (Unix) or service (Windows) is not running
</pre>

* ### 3.2 Entering Queries
  * Keywords may be entered in any lettercase
  * You can even enter multiple statements on a single line. Just end each one with a semicolon mysql determines where your statement ends by looking for the terminating semicolon, not by looking for the end of the input line. (In other words, mysql accepts free-format input: it collects input lines but does not execute them until it sees the semicolon.)

  * If you decide you do not want to execute a query that you are in the process of entering, cancel it by typing \c:

  * Prompt Meaning
<pre>
mysql> Ready for new query
->     Waiting for next line of multiple-line query
'>     Waiting for next line, waiting for completion of a string that began with a single quote (“'”)
">     Waiting for next line, waiting for completion of a string that began with a double quote (“"”)
`>     Waiting for next line, waiting for completion of an identifier that began with a backtick (“`”)
/*>    Waiting for next line, waiting for completion of a comment that began with /*
</pre>

* ### 3.3 Creating and Using a Database

  * GRANT ALL ON menagerie.* TO 'your_mysql_name'@'your_client_host';

  * 3.3.1 Creating and Selecting a Database
    * Under Unix, database names are case sensitive

  * 3.3.2 Creating a Table

  * 3.3.3 Loading Data into a Table
    * You could create a text file pet.txt containing one record per line, with values separated by tabs, and given in the order in which the columns were listed in the CREATE TABLE statement. For missing values (such as unknown sexes or death dates for animals that are still living), you can use NULL values. To represent these in your text file, use \N (backslash, capital-N). For example, the record for Whistler the bird would look like this (where the whitespace between values is a single tab character):
<pre>
Whistler Gwen bird \N 1997-12-09 \N
</pre>
To load the text file pet.txt into the pet table, use this statement:
<pre>
mysql> LOAD DATA LOCAL INFILE '/path/pet.txt' INTO TABLE pet;
Windows: LINES TERMINATED BY '\r\n'
OS X: LINES TERMINATED BY '\r'
</pre>

    * 3.3.4 [Retrieving Information from a Table](https://github.com/liushuangxi/notes/wiki/Mysql-Retrieving Information from a Table)

* ### 3.4 Getting Information About Databases and Tables

* ### 3.5 Using mysql in Batch Mode
  * If you want the script to continue even if some of the statements in it produce errors, you should use
the --force command-line option.
<pre>shell> mysql < batch-file</pre> 

* ### 3.6 [Examples of Common Queries](https://github.com/liushuangxi/notes/wiki/Mysql-Examples of Common Queries)

* ### 3.7 Using MySQL with Apache
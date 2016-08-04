* ### 4.2.1 Invoking MySQL Programs

* ### 4.2.2 Connecting to the MySQL Server
  * --protocol
<pre>
TCP     TCP/IP connection to local or remote server      All
SOCKET  Unix socket file connection to local server      Unix only
PIPE    Named-pipe connection to local or remote server  Windows only
MEMORY  Shared-memory connection to local server         Windows only
</pre>

* ### 4.2.3 Specifying Program Options
  * if an option is specified multiple times, the last occurrence takes precedence
  * if conflicting or related options are given, later options take precedence over earlier options
  * MySQL programs determine which options are given first by examining environment variables, then by reading option files, and then by checking the command line. This means that environment variables have the lowest precedence and command-line options the highest

* ### 4.2.4 Using Options on the Command Line

* ### 4.2.5 Program Option Modifiers

* ### 4.2.6 Using Option Files

* ### 4.2.7 Command-Line Options that Affect Option-File Handling

* ### 4.2.8 Using Options to Set Program Variables

* ### 4.2.9 Option Defaults, Options Expecting Values, and the = Sign

* ### 4.2.10 Setting Environment Variables

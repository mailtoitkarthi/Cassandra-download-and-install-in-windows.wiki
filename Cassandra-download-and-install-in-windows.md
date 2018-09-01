Welcome to the Cassandra-download-and-install-in-windows wiki!

If you want the basic binaries to run on Windows (like in the getting started page – [http://wiki.apache.org/cassandra/GettingStarted](http://wiki.apache.org/cassandra/GettingStarted)), follow these simple steps:

1. Java – as a prerequisite – (make sure JAVA_HOME is set)
2. Download the Cassandra binaries from [Downloads](http://www.apache.org/dyn/closer.lua/cassandra/3.11.3/apache-cassandra-3.11.3-bin.tar.gz)
3. Extract to c:\cassandra
4. Under c:\cassandra create these 4 folders: data, commitlog, saved_caches, log
Edit c:\cassandra\conf\cassandra.yaml file: replace “/var/lib/cassandra/” with “c:\cassandra\” (3 times)
Edit c:\cassandra\conf\log4j-server.propertie file: replace “/var/log/cassandra/” with “c:\cassandra\log” (1 time)
5. Start Cassandra engine – from a command line run: c:\cassandra\bin\cassandra.bat. You should be getting: “Listening for thrift clients…”
6. Start Cassandra CLI – from a command line run: c:\cassandra\bin\cassandra-cli.bat. You should be getting: “Welcome to Cassandra CLI”
7. Done!
You can now keep going with the getting-started page, skip to step 4
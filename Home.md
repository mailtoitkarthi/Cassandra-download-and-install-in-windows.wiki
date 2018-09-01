Welcome to the Cassandra-download-and-install-in-windows wiki!

If you want the basic binaries to run on Windows (like in the getting started page – http://wiki.apache.org/cassandra/GettingStarted), follow these simple steps:

Java – as a prerequisite – (make sure JAVA_HOME is set)
Download the tarball from http://cassandra.apache.org/download/
Extract to c:\cassandra
Under c:\cassandra create these 4 folders: data, commitlog, saved_caches, log
Edit c:\cassandra\conf\cassandra.yaml file: replace “/var/lib/cassandra/” with “c:\cassandra\” (3 times)
Edit c:\cassandra\conf\log4j-server.propertie file: replace “/var/log/cassandra/” with “c:\cassandra\log” (1 time)
Start Cassandra engine – from a command line run: c:\cassandra\bin\cassandra.bat. You should be getting: “Listening for thrift clients…”
Start Cassandra CLI – from a command line run: c:\cassandra\bin\cassandra-cli.bat. You should be getting: “Welcome to Cassandra CLI”
Done!
You can now keep going with the getting-started page, skip to step 4
Welcome to the Cassandra-download-and-install-in-windows wiki!

If you want the basic binaries to run on Windows (like in the getting started page – [http://wiki.apache.org/cassandra/GettingStarted](http://wiki.apache.org/cassandra/GettingStarted)), follow these simple steps:

1. Java – as a prerequisite – (make sure JAVA_HOME is set)
2. Phyton(2.7.x) [Download](https://www.python.org/downloads/release/python-2715/) - as prerequisite - (make sure add in Path varialble eg . Under System variables select the Variable Path and Click on Edit and Append “;C:\Python27” to the value of path as in the below image and click on ok.)
2. Download the Cassandra binaries from [Downloads](http://www.apache.org/dyn/closer.lua/cassandra/3.11.3/apache-cassandra-3.11.3-bin.tar.gz)
3. Extract to c:\cassandra
4. Install python thrift Module [Download](https://pypi.org/project/thrift/)
5. Extracted Thrift in C:\wamp64\python\thrift-0.10.0
6. Then execute like this C:\wamp64\python\thrift-0.10.0>python setup.py install
7. Start Cassandra engine – from a command line run: c:\cassandra\bin\cassandra.bat. You should be getting: “Listening for thrift clients…”
8. Open new cmd and Start Cassandra CLI – from a command line run: c:\cassandra\bin\cqlsh.bat You should be getting: “Welcome to Cassandra CLI”
9. Done! Enjoy !
10. You can now keep going with the getting-started page, skip to step 6
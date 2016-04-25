### Building Apache Cassandra

Apache Cassandra is a scalable and fault-tolerant distributed NoSQL database with support for column indexes and denormalized collections. The stable release of Cassandra 3.0 has been built and tested on Linux on z Systems.

_**General Notes:**_  
i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### Building Apache Cassandra 3.0 with OpenJDK

The following build instructions have been tested with Apache Cassandra 3.0 on Linux on Z Systems with Java OpenJDK.

### Step 1: Install the dependencies:

* RHEL 7:
```
sudo yum install -y git which java-1.8.0-openjdk-devel.s390x gcc-c++ make automake autoconf libtool libstdc++-static tar wget patch words libXt-devel libX11-devel
```
* SLES12:
```
sudo zypper in -y wget mercurial tar zip gcc-c++ wget java-1_7_0-openjdk-devel unzip xorg-x11-proto-devel xorg-x11-devel  alsa-devel cups-devel automake autoconf ccache
sudo zypper in libffi48-devel
cd <source_root>
wget http://ftp.gnu.org/gnu/make/make-3.82.tar.gz
tar -xvf make-3.82.tar.gz
cd <source_root>/make-3.82/
sh configure
sh build.sh
export PATH=$PATH:<source_root>/make-3.82/
```
### Step 2: Set environment variables:
```    
unset JAVA_TOOL_OPTIONS
export LANG="en_US.UTF-8"
export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"

```        
### Step 3: Install ANT:
```
cd <source_root>
wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.9.2-bin.tar.gz
tar -xvf apache-ant-1.9.2-bin.tar.gz
cd apache-ant-1.9.2
export ANT_HOME=`pwd`
cd bin
export PATH=$PATH:`pwd`

```
### Step 4: Build open JDK8(only for SLES12): 
```
cd <source_root>
hg clone http://hg.openjdk.java.net/jdk8u/jdk8u60/

cd <source_root>/jdk8u60/
bash ./get_source.sh
bash ./configure --with-jvm-variants=zero --with-cacerts-file=/usr/lib64/jvm/java-1.7.0-openjdk-1.7.0/jre/lib/security/cacerts

make DEBUG_BINARIES=true all
* Note: Don't set JAVA_HOME before building Open-JDK, it might give issues
```

### Step 5: Install the required version of Snappy-Java which supports System-Z architecture:
 ```
cd <source_root>
git clone https://github.com/xerial/snappy-java.git
cd <source_root>/snappy-java
git checkout develop
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk (For RHEL7)
export JAVA_HOME=/usr/lib64/jvm/java-1.7.0 (For SLES12)
make IBM_JDK_7=1 USE_GIT=1 GIT_SNAPPY_BRANCH=master GIT_REPO_URL=https://github.com/google/snappy.git
```

### Step 6: Build and install the required dependencies for Apache Cassandra 3.0:
```
* Build jna:
    ```
    cd <source_root>
    git clone https://github.com/java-native-access/jna.git
    cd <source_root>/jna
    ant

    ```

* Build Javascript Engine
    ```
    First build js.jar required for the engine
        ```
        cd /<source_root>
        git clone https://github.com/mozilla/rhino.git
        cd /<source_root>/rhino
        ant jar
        ```
        cp  /<source_root>/rhino/build/rhino1.7.8-SNAPSHOT/js.jar /<source_root>/apache-ant-1.9.2/lib/
        cp  /<source_root>/rhino/build/rhino1.7.8-SNAPSHOT/js.jar /<source_root>/cassandra/lib/

    cd <source_root>
    svn checkout https://svn.java.net/svn/scripting~svn 
    rm "<source_root>/scripting~svn/trunk/engines/javascript/lib/js.jar"
    cp  <source_root>/rhino/build/rhino1.7.8-SNAPSHOT/js.jar "<source_root>/scripting~svn/trunk/engines/javascript/lib/"
    cd "<source_root>/scripting~svn/trunk/engines/javascript/make/"
    ant clean all

```
### Step 6: Build Cassandra

* Export environment variables for java as well as set the required options for building Cassandra using ANT:
```
export JAVA_HOME=<source_root>/jdk8u60/build/linux-s390x-normal-zero-release/images/j2sdk-image
export PATH=<source_root>//jdk8u60/build/linux-s390x-normal-zero-release/images/j2sdk-image/bin/:$PATH
export ANT_OPTS="-Xms4G -Xmx4G"
```    
cd <source_root>
git clone https://github.com/apache/cassandra.git
cd cassandra
git checkout cassandra-3.0
```        
* Replace the original Snappy-Java jar and JNA jar files in the lib folder with the ones build in the previous steps:
```
rm /<source_root>/cassandra/lib/snappy-java-1.1.1.7.jar
cp /<source_root>/snappy-java/target/snappy-java-1.1.3-SNAPSHOT.jar /<source_root>/cassandra/lib/snappy-java-1.1.3.jar

rm /<source_root>/cassandra/lib/jna-4.0.0.jar
cp /<source_root>/jna/build/jna.jar /<source_root>/cassandra/lib/jna.jar

```    

* Add the required unlimited access policy files to make sure the test-case can execute properly:
```
    cp /<source_root>/jdk8u60/build/linux-s390x-normal-zero-release/jdk/jce/unsigned/policy/unlimited/local_policy.jar /jdk8u60/build/linux-s390x-normal-zero-release/images/j2sdk-image/jre/lib/security/

    cp /<source_root>/jdk8u60/build/linux-s390x-normal-zero-release/jdk/jce/unsigned/policy/unlimited/local_policy.jar /jdk8u60/build/linux-s390x-normal-zero-release/images/j2re-image/lib/security/
    
```
* Set per thread memory to higher value for cql-tests to execute smoothly(All the -Xss should be set to 512k)
```
    vi /<source_root>/casssandra/build.xml
    
    Change the following 2 occurence(line 1379 and 1421 the ones related to CQL) of Xss to higher value
    
        <jvmarg value="-ea"/>
        <jvmarg value="-Xss256k"/>
        <jvmarg value="-Dcassandra.memtable_row_overhead_computation_step=100"/>
        To
        <jvmarg value="-ea"/>
        <jvmarg value="-Xss512k"/>
        <jvmarg value="-Dcassandra.memtable_row_overhead_computation_step=100"/>
        
        and
        
        <jvmarg value="-ea"/>
        <jvmarg value="-Xss256k"/>
        <jvmarg value="-Dcassandra.test.use_prepared=${cassandra.test.use_prepared}"/>
        To
        <jvmarg value="-ea"/>
        <jvmarg value="-Xss512k"/>
        <jvmarg value="-Dcassandra.test.use_prepared=${cassandra.test.use_prepared}"/>
        
```

* Build Apache Cassandra:
```
cd /<source_root>/cassandra
ant
```
    * The Apache Cassandra jar file is available under the bin folder.
 
### Step 7: (Optional) Run the unit tests:

* Run the Cassandra test suite         
```
cd /<source_root>/cassandra/
ant test
```        
_**Note:**_ 
_At present few test cases are failing, failed test cases are reproduced on x86 except LegacySSTableTest and ClientModeSSTableTest. Try below changes related to system Z to avoid test case failures due to timeout._

*  Patch the code to make it work correctly for Linux on Z. 
```
    wget https://issues.apache.org/jira/secure/attachment/12783543/11054-3.0.patch
    patch -p1 < 11054-3.0.patch 	
```  

*  Set keycache size to 12 MB in `/<source_root>/cassandra/test/conf/cassandra.yaml` file. 
```
    key_cache_size_in_mb: 12
``` 
*  Try to run failed test case individually using below command.
```
    e.g.
    ant test -Dtest.name=KeyCacheCqlTest
```
*  Replace time out value in build.xml file as shown below
```
    Older Value:
    <property name="test.timeout" value="60000" />
    <property name="test.long.timeout" value="600000" />
    <property name="test.burn.timeout" value="600000" /> 
    New Value:
    <property name="test.timeout" value="3600000" />
    <property name="test.long.timeout" value="3600000" />
    <property name="test.burn.timeout" value="3600000" /> 
```
*  Replace timeout value in particular test case
```
    e.g. In IndexSummaryManagerTest.java test for function testRedistributeSummaries replace
       
    Old Value:
    @Test(timeout = 10000) 
    New Value:
    @Test(timeout = 30000)
``` 
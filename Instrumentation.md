### Example

#### Get the stuff

![Tomcat](https://tomcat.apache.org/res/images/tomcat.png)

* Download Tomcat from [here](https://downloads.apache.org/tomcat/tomcat-9/v9.0.45/bin/apache-tomcat-9.0.45.tar.gz).

* Download [Nod4J](https://github.com/k-shimari/nod4j/releases/tag/v0.2.3)

* <del>Download [selogger](https://github.com/takashi-ishio/selogger/releases/tag/v0.2.3)</del>
Clone git repository https://github.com/sedgewickmm18/selogger and build the package with `mvn package -Dmaven.test.skip=true`

* Download the tomcat sample [sample.war](http://tomcat.apache.org/tomcat-9.0-doc/appdev/sample/)

#### Extract

* Untar tomcat - it runs from the subdirectory where you unpack it. This subdirectory is typically referred to as $CATALINA_HOME

* Copy nod4j and selogger into $CATALINA_HOME/lib

* Copy sample.war into $CATALINA/webapps

* Create a file $CATALINA_HOME/bin/setenv.sh with the line
`CATALINA_OPTS="$CATALINA_OPTS -javaagent:$CATALINA_HOME/lib/selogger-0.2.3.jar=output=/tmp/tomcat.trace"` 

* Run tomcat with `$CATALINA_HOME/bin/startup.sh`

#### Use Tomcat

Point your browser to `localhost:8080/sample`


![image](https://github.com/sedgewickmm18/deep-learning-for-web-attack-detection/blob/main/images/tomcat_hello_world.png)


#### View traces

The file /tmp/tomcat.trace/dataids will grow with the stack trace records for **static** call. This is how it looks like:

```
1033911,1126,17591,45,16,CALL,V,CallType=Static,Instruction=INVOKESTATIC,Owner=org/apache/el/util/MessageFactory,Name=get,Desc=(Ljava/lang/String;[Ljava/lang/Object;)Ljava/lang/String;
1033912,1126,17591,45,16,CALL_PARAM,Ljava/lang/Object;,CallParent=1033911,Index=0,Type=Ljava/lang/String;
1033913,1126,17591,45,16,CALL_PARAM,Ljava/lang/Object;,CallParent=1033911,Index=1,Type=[Ljava/lang/Object;
1033914,1126,17591,45,16,CALL_RETURN,Ljava/lang/Object;,CallParent=1033911,Type=Ljava/lang/String;
1033915,1126,17591,45,17,CALL,V,CallType=ReceiverNotInitialized,NewParent=1033903,Instruction=INVOKESPECIAL,Owner=javax/el/ELException,Name=<init>,Desc=(Ljava/lang/String;)V
1033916,1126,17591,45,17,CALL_PARAM,Ljava/lang/Object;,CallParent=1033915,Index=1,Type=Ljava/lang/String;
1033917,1126,17591,45,17,CALL_RETURN,V,CallParent=1033915,Type=V
1033918,1126,17591,45,17,NEW_OBJECT_CREATED,Ljava/lang/Object;,CallParent=1033915,NewParent=1033903
1033919,1126,17591,45,18,METHOD_THROW,Ljava/lang/Object;,
1033920,1126,17591,45,19,LABEL,I,Label=L00019
1033921,1126,17591,48,23,LOCAL_LOAD,Ljava/lang/Object;,Var=1,Name=image,Type=Ljava/lang/String;
1033922,1126,17591,48,24,PUT_INSTANCE_FIELD,Ljava/lang/Object;,Owner=org/apache/el/parser/AstDotSuffix,FieldName=image,Type=Ljava/lang/String;
1033923,1126,17591,48,24,PUT_INSTANCE_FIELD_VALUE,Ljava/lang/Object;,Parent=1033922,Owner=org/apache/el/parser/AstDotSuffix,FieldName=image,Type=Ljava/lang/String;
1033924,1126,17591,48,25,LABEL,I,Label=L00025
1033925,1126,17591,49,27,METHOD_NORMAL_EXIT,V,
1033926,1126,17591,49,28,LABEL,I,Label=L00028
1033927,1126,17591,49,29,CATCH_LABEL,I,ExceptionalExit
1033928,1126,17591,49,29,CATCH,Ljava/lang/Object;,ExceptionalExit
1033929,1126,17591,49,29,METHOD_EXCEPTIONAL_EXIT,Ljava/lang/Object;,ExceptionalExit-Rethrow
```

Along with the static method description, the dynamic call including timestamps is logged in `recentdata.txt`. This is how it looks like:

```
134,3,3,1623346986063,java.lang.String@1ea80beb:"\"${catalina.base}/lib\",\"${catalina.base}/lib/*.jar\",\"${catalina.home}/lib\",\"${catalina.home}/lib/*.jar\"",27410,0,java.lang.String@1fa477b8:"",42803,0,java.lang.String@3149ea3e:"",42869,0
136,3,3,1623346986063,java.lang.String@1ea80beb:"\"${catalina.base}/lib\",\"${catalina.base}/lib/*.jar\",\"${catalina.home}/lib\",\"${catalina.home}/lib/*.jar\"",27411,0,java.lang.String@1fa477b8:"",42804,0,java.lang.String@3149ea3e:"",42870,0
137,3,3,1623346986063,java.lang.String@543e2ced:"",27412,0,java.lang.String@543e2ced:"",42805,0,java.lang.String@543e2ced:"",42871,0
138,3,3,1623346986063,java.lang.String@1ea80beb:"\"${catalina.base}/lib\",\"${catalina.base}/lib/*.jar\",\"${catalina.home}/lib\",\"${catalina.home}/lib/*.jar\"",27413,0,java.lang.String@1fa477b8:"",42806,0,java.lang.String@3149ea3e:"",42872,0
139,3,3,1623346986063,java.lang.String@543e2ced:"",27414,0,java.lang.String@543e2ced:"",42807,0,java.lang.String@543e2ced:"",42873,0
140,3,3,1623346986063,false,27415,0,true,42808,0,true,42874,0
142,2,2,1623346986063,141,42809,0,141,42875,0
143,2,2,1623346986063,0,42810,0,0,42876,0
144,2,2,1623346986063,java.net.URLClassLoader@2925bf5b,42811,0,java.net.URLClassLoader@2925bf5b,42877,0
145,2,2,1623346986063,java.net.URLClassLoader@2925bf5b,42812,0,java.net.URLClassLoader@2925bf5b,42878,0
146,1,1,1623346986063,141,27416,0
147,1,1,1623346986063,0,27417,0
148,1,1,1623346986063,java.lang.String@1ea80beb:"\"${catalina.base}/lib\",\"${catalina.base}/lib/*.jar\",\"${catalina.home}/lib\",\"${catalina.home}/lib/*.jar\"",27418,0
```

In both files the first entry is a **common* numeric index.

#### ToDo

Obviously the stack trace recording is not sufficient the way it is right now. It lacks

* Access to string arguments to extract features such as length, special characters and specific substrings
* Timestamps
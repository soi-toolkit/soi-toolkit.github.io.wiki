# Source Code Generators

## Maven based generators

### Setup
To be able to run the generators from the command prompt you only need Java SE / or later and Maven to be installed (as describen in the Installation Guide).

The generators can be launched with the command:

    mvn org.soitoolkit.tools.generator:soitoolkit-generator-maven-plugin:${version}:${generator-goal} -Darg1=value1 ...

E.g.:

    mvn org.soitoolkit.tools.generator:soitoolkit-generator-maven-plugin:0.4.1:genIC -DoutDir=ic1

The generators can also be launched with a shorter command:

    mvn soitoolkit-generator:${generator-goal}

E.g.:

    mvn soitoolkit-generator:genIC -DoutDir=ic1

The shorter command-form requires that you have specified the following Plugin Group in your Maven `settings.xml`-file:

    <pluginGroups>
      <pluginGroup>org.soitoolkit.tools.generator</pluginGroup>
    </pluginGroups>


### Sample usage
    $ mvn soitoolkit-generator:genICV2 -DartifactId=ic1 -DgroupId=org.myorg.ic1
    $ cd ic1
    $ mvn soitoolkit-generator:genServiceV2 -Dservice=reqResp1 -DmessageExchangePattern=Request/Response -DinboundTransport=SOAPHTTP -DoutboundTransport=RESTHTTP
    $ mvn soitoolkit-generator:genServiceV2 -Dservice=oneway1 -DmessageExchangePattern=One-Way -DinboundTransport=JMS -DoutboundTransport=JMS
    $ mvn install
    $ mvn studio:studio
    
Import the project in Anypoint Studio and Enjoy!    
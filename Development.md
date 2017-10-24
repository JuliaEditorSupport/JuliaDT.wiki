> [Wiki](Home) ▸ **Development**

## Requirements
1. [Java 7+](http://www.oracle.com/technetwork/java/javase/overview/index.html)
2. [Maven  3.3.3+](https://maven.apache.org/)
3. [Julia](http://julialang.org/downloads/)

## Maven

|Profile|Command|Usage|Plugins|
|:----|:-------|:-----------|:-------|
|default|`mvn clean install`|local/dev|[formatter](https://maven-java-formatter-plugin.googlecode.com/svn/site/0.3.1/usage.html)|
|strict|`mvn clean install -P strict`|[travis](https://travis-ci.org/JuliaComputing/JuliaDT) <br/> dev (pre-commit)|[checkstyle](https://maven.apache.org/plugins/maven-checkstyle-plugin/), [enforcer](http://maven.apache.org/enforcer/maven-enforcer-plugin/), [findbugs](http://findbugs.sourceforge.net/), [formatter](https://maven-java-formatter-plugin.googlecode.com/svn/site/0.3.1/usage.html)|
    
## Eclipse
1. Install [Eclipse PDE](https://projects.eclipse.org/projects/eclipse.pde)
2. Install the Dynamic Languages Toolkit - Core Frameworks (for the Mars release this is available on the update site http://download.eclipse.org/releases/mars)
3. Install Eclipse Maven Plugin (M2Eclipse - http://download.eclipse.org/technology/m2e/releases)
4. Add the [Antlr Runtime Plugin](http://central.maven.org/maven2/org/antlr/antlr4-runtime/4.5.2-1/antlr4-runtime-4.5.2-1.jar) to the **Eclipse/dropins** directory
5. Import as a Maven project
6. Run as an Eclipse Application 

## To Run 

    cd <project home>/com.juliacomputing.jldt.eclipse.repository/target/products
    cp jldt.product-<platform>.zip <installation directory>
    cd <installation directory>
    unzip jldt.product-<platform>.zip
    launch

 

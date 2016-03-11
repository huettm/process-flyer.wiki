To build the process-flyer project you will need:

* Maven 3.0.5
* Java 1.8 (für den GWT-Part egal, aber mein Vorschlag für die Server-Seite)
* GWT 2.8-beta1
* Parallax3D 1.6 jar

There is no repository for the parallax3D jar so you have to install it yourself:
mvn install:install-file '-Dfile=parallax-1.6.jar' '-DgroupId=org.parallax3d' '-DartifactId=parallax' '-Dversion=1.6' '-Dpackaging=jar'

Start the project with: mvn gwt:run

# Jackson Core: Databind

## Licensing

Project is licensed under Apache License 2.0 (http://www.apache.org/licenses/LICENSE-2.0.txt) like all official Jackson components.

FasterXML also explicitly allows users to alternatively license component under [Lesser GPL (LGPL) 2.1](http://www.gnu.org/copyleft/lesser.html) up to and including version 2.2.
If so, they may want to repackage artifacts to reflect their choice of license to use

For alternate licensing arrangements, please contact `info` at `fasterxml.com`: commercial licensing is also available.

## Documentation

### Reference manual

* [Databind-specific annotations](Databind-Annotations) (beyond core annotations)
* On/off features:
    * [Mapper](Mapper-Features)
    * [Deserialization](Deserialization-Features)
    * [Serialization](Serialization-Features)

## Javadocs

### 2.x

* [2.9](http://FasterXML.github.com/jackson-databind/javadoc/2.9/)
* [[2.8 | http://FasterXML.github.com/jackson-databind/javadoc/2.8/]]
* [[2.7 | http://FasterXML.github.com/jackson-databind/javadoc/2.7/]]
* [[2.6 | http://FasterXML.github.com/jackson-databind/javadoc/2.6/]]
* [[2.5 | http://FasterXML.github.com/jackson-databind/javadoc/2.5/]]
* [[2.4 | http://FasterXML.github.com/jackson-databind/javadoc/2.4/]]
* [[2.3 | http://FasterXML.github.com/jackson-databind/javadoc/2.3.0/]]
* [[2.2 | http://FasterXML.github.com/jackson-databind/javadoc/2.2.0/]]
* [[2.1 | http://FasterXML.github.com/jackson-databind/javadoc/2.1.0/]]
* [[2.0 | http://FasterXML.github.com/jackson-databind/javadoc/2.0.6/]]

### 1.x

(note: Jackson 1.x did NOT separate javadocs by component, so this includes ALL parts, streaming parser, mapper/databind, extensions)

* [1.9](http://FasterXML.github.com/jackson-databind/javadoc/1.9/)

## External

* [FasterXML Jackson Wiki](http://wiki.fasterxml.com/JacksonHome) has documentation for all Jackson 1.x modules (much of which is still relevant for 2.x as well)
* [CowTalk Blog](http://cowtowncoder.com/blog/blog.html) has many Jackson-related entries

## Download

The most convenient method for using Jackson is to use Maven repositories and build/deploy system that can access versions there. But here are quick links to publish directories for cases where manual jar installation is necessary.

### Stable versions

Note: designation in parenthesis indicates whether new patch releases may be issued for branch -- typically we try to keep 2 open branches.

* [2.9.0](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.9.0/jackson-databind-2.9.0.jar) (30-Jul-2017) (open branch)
* [2.8.9](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.8.9/jackson-databind-2.8.9.jar) (12-Jun-2017) (open branch)
* [2.7.9](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.7.9/jackson-databind-2.7.9.jar) (04-Feb-2017) (open branch)
* [[2.6.7 | http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.6.7/jackson-databind-2.6.7.jar ]] (05-Jun-2016) (closed branch)
* [[2.5.5 | http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.5.5/jackson-databind-2.5.5.jar ]] (07-Dec-2015) (closed branch)
* [[2.4.6.1 | http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.4.6.1/jackson-databind-2.4.6.1.jar ]] (10-Jun-2015) (closed branch)
* [[2.3.5 | http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.3.5/jackson-databind-2.3.5.jar ]] (14-Jan-2015) (closed branch) (last JDK 1.5 / Scala 2.9 compatible version)
* [[2.2.4 | http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.2.4/jackson-databind-2.2.4.jar ]] (10-Jun-2014)
* [[2.1.5 | http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.1.5/jackson-databind-2.1.5.jar ]] (02-May-2013)
* [[2.0.6 | http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.0.6/jackson-databind-2.0.6.jar ]] (05-Sep-2012)

### Older

For earlier (1.x) Jackson versions, go to the [Old Download page](http://wiki.fasterxml.com/JacksonDownload)

### Snapshots

Snapshots can be found from Sonatype Maven Snapshot repository:

```xml
<snapshotRepository>
  <id>sonatype-nexus-snapshots</id>
  <name>Sonatype Nexus Snapshots</name>
  <url>https://oss.sonatype.org/content/repositories/snapshots</url>
</snapshotRepository>
```

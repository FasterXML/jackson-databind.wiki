# Jackson Core: Databind

## Licensing

Project is licensed under Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0.txt) like all official Jackson components.

## Documentation

### Reference manual

* [Databind-specific annotations](Databind-Annotations) (beyond core annotations)
* On/off features:
    * [MapperFeature](Mapper-Features)
    * [DeserializationFeature](Deserialization-Features)
    * [SerializationFeature](Serialization-Features)
    * [DatatypeFeature](DatatypeFeatures) (2.14+)
         * [EnumFeature](EnumFeatures)
         * [JsonNodeFeature](JsonNodeFeatures)

### Developer-oriented

* [(Json)Deserializer Discovery (Jackson 2.x)](Deserializer-Discovery-2.x)

## Javadocs

* v2.x Javadoc for [jackson-databind](https://www.javadoc.io/doc/com.fasterxml.jackson.core/jackson-databind/latest)
* v1.x Javadoc for [jackson-mapper-asl](https://www.javadoc.io/doc/org.codehaus.jackson/jackson-mapper-asl/1.9.13) (previous name for this component)

## External

* [Cowtowncoder Blog on Medium](https://cowtowncoder.medium.com/) has many Jackson- and Java-related entries
* [old CowTalk Blog (<= 2013)](https://cowtowncoder.com/blog/blog.html) has many Jackson-related entries

## Download

The most convenient method for using Jackson is to use Maven repositories and build/deploy system that can access versions there. But here are quick links to publish directories for cases where manual jar installation is necessary.

### Stable versions

For full version status, see [Jackson Releases](https://github.com/FasterXML/jackson/wiki/Jackson-Releases) wiki.

### Snapshots

Snapshots can be found from Sonatype Maven Snapshot repository:

```xml
  <repository>
    <id>central-snapshots</id>
    <name>Sonatype Central Portal (snapshots)</name>
    <url>https://central.sonatype.com/repository/maven-snapshots</url>
    <releases><enabled>false</enabled></releases>
    <snapshots><enabled>true</enabled></snapshots>
  </repository>
```

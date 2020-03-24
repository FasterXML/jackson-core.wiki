# Jackson Core: Streaming

## Licensing

Project is licensed under Apache License 2.0 (http://www.apache.org/licenses/LICENSE-2.0.txt) like all official Jackson components.

FasterXML also explicitly allows users to alternatively license component under [Lesser GPL (LGPL) 2.1](http://www.gnu.org/copyleft/lesser.html) up to and including version 2.2.
If so, they may want to repackage artifacts to reflect their choice of license to use.

## Documentation

Streaming API defines sets of simple on/off features.
Jackson 2.10 introduced a change in how features are structured so that
earlier `JsonParser.Feature`/`JsonGenerator.Feature` set was split into 4 new types,
to separate JSON-specific features from general "format-agnostic" features.

* [JsonFactory.Feature](JsonFactory-Features)
* 2.9 and before
    * [JsonParser.Feature](JsonParser-Features) (pre-2.10)
    * [JsonGenerator.Feature](JsonGenerator-Features) (pre-2.10)
* 2.10 and after
    * General
        * [StreamReadFeature](StreamReadFeatures) (2.10+)
        * [StreamWriteFeature](StreamWriteFeatures) (2.10+)
    * JSON-specific
        * [JsonReadFeature](JsonReadFeatures) (2.10+)
        * [JsonWriteFeature](JsonWriteFeatures) (2.10+)

## Javadocs

### 2.x

* [2.11 (rc1)](http://FasterXML.github.com/jackson-core/javadoc/2.11.rc1/) (NOTE: pre-release / release candidate)
* [2.10](http://FasterXML.github.com/jackson-core/javadoc/2.10/)
* [2.9](http://FasterXML.github.com/jackson-core/javadoc/2.9/)
* [2.8](http://FasterXML.github.com/jackson-core/javadoc/2.8/)
* [2.7](http://FasterXML.github.com/jackson-core/javadoc/2.7/)
* [2.6](http://FasterXML.github.com/jackson-core/javadoc/2.6/)
* [2.5](http://FasterXML.github.com/jackson-core/javadoc/2.5/)
* [2.4](http://FasterXML.github.com/jackson-core/javadoc/2.4/)
* [[2.3 | http://FasterXML.github.com/jackson-core/javadoc/2.3.0/]]
* [[2.2 | http://FasterXML.github.com/jackson-core/javadoc/2.2.0/]]
* [[2.1 | http://FasterXML.github.com/jackson-core/javadoc/2.1.1/]]
* [[2.0 | http://FasterXML.github.com/jackson-core/javadoc/2.0.6/]]

### 1.x

(note: Jackson 1.x did NOT separate javadocs by component, so this includes ALL parts, streaming parser, mapper/databind, extensions)

* [1.9](http://FasterXML.github.com/jackson-core/javadoc/1.9/)

### Related

* [FasterXML Jackson Wiki](http://wiki.fasterxml.com/JacksonHome) has documentation for all Jackson 1.x modules (much of which is still relevant for 2.x as well)
* [Jackson-docs](https://github.com/FasterXML/jackson-docs) is the Jackson 2.x documentation hub
* [Jackson Github portal](../jackson) contains links to all official Jackson components

### External

* [CowTalk Blog](http://cowtowncoder.com/blog/blog.html) is a Blog specialized on Jackson

## Download

### Links to recent versions

Note: designation in parenthesis indicates whether new patch releases may be issued for branch -- typically we try to keep 2 open branches.

Note: this list is often out-of-date with respect to actual latest release from each branch.
For more up-to-date information, check out Maven Central or [Mvn Repository](http://mvnrepository.com/).

* 2.10 (open)
    * [2.10.0](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.10.0/jackson-core-2.10.0.jar) (26-Sep-2019)
* 2.9 (open)
    * [2.9.10](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.9.10/jackson-core-2.9.10.jar) (Sep 2019)
* 2.8 (closed)
    * [2.8.10](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.8.10/jackson-core-2.8.10.jar) (24-Aug-2017)
* 2.7 (closed)
    * [2.7.9](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.7.9/jackson-core-2.7.9.jar) (04-Feb-2017)
* ... for older versions, have a look at http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/

### Snapshots

Snapshots can be found from Sonatype Maven Snapshot repository:

```xml
<snapshotRepository>
  <id>sonatype-nexus-snapshots</id>
  <name>Sonatype Nexus Snapshots</name>
  <url>https://oss.sonatype.org/content/repositories/snapshots</url>
</snapshotRepository>
```

# Jackson Streaming: JsonFactory.Feature

Jackson Streaming API has a set of on/off features that change aspects that have effect on both reading and writing JSON. Settings are set on `JsonFactory`, and generally can NOT be dynamically changed after first `JsonParser` or `JsonGenerator` has been created.

```java
JsonFactory f = new JsonFactory();
f.disable(JsonFactory.Feature.CANONICALIZE_FIELD_NAMES);
```

## Name canonicalization

These features determine if and how canonicalization of JSON Object property names is done.

* **CANONICALIZE_FIELD_NAMES** (default: true)
    * Means that once name `String` is decoded from input (`byte` or `char` stream), it will be added in a symbol table, to reduce overhead of decoding same name next time it is seen (by any parser constructed by same factory)
* **INTERN_FIELD_NAMES** (default: true)
    * If canonicalization is enabled, this feature determines whether `String` decoded is also interned (using `String.intern()`) or not -- doing that can help further improve deserialization performance since identity comparison may be used.
    * If names are unlikely to repeat, or if sheer number of distinct names is huge (in tens of thousands or above), it may make sense to disable this feature.
* **FAIL_ON_SYMBOL_HASH_OVERFLOW** (default:true) (added in 2.4)
    * Since canonicalization uses hash-based approach for resolving byte-/char-sequences into names, it is theoretically possible to construct sets of names that have exceptionally high rate of collision. If so, performance of hash lookups may be severely degraded. To guard against this possibility, symbol table uses heuristics to detect likely attack, based on unusually high number of collisions.
    * NOTE: hashing in use is NOT the same as what `java.lang.String` used with JDK 7 and before, and is therefore NOT vulnerable to the same attack (i.e. need attack specifically tailored to attack Jackson's hashing scheme)
    * In unlikely event that the exception is triggered for valid data, it may make sense to either disable this feature, or to disable canonicalization. However, Jackson authors would also like to be notified for such usage as it may point to an issue with hashing scheme -- so please file an issue if you encounter this problem.
    * Only relevant if canonicalization is enabled

## Related

* [Generator Features](JsonGenerator Features)
* [Parser Features](JsonParser Features)
* Links to [All Generic Jackson Features](../../jackson-databind/wiki/JacksonFeatures)
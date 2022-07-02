## How to migrate from other gems

As far as I know, major prior arts are below

### [ulid gem](https://rubygems.org/gems/ulid) - [rafaelsales/ulid](https://github.com/rafaelsales/ulid)

It is just providing basic `String` generator only.
So you can replace the code as below

```diff
-ULID.generate
+ULID.generate.to_s
```

NOTE: In version before `1.3.0`, timestamps might not be correct value.

1. [Sort order does not respect millisecond ordering](https://github.com/rafaelsales/ulid/issues/22)
1. [Fixed in this PR](https://github.com/rafaelsales/ulid/pull/23)
1. [Released in 1.3.0](https://github.com/rafaelsales/ulid/compare/1.2.0...v1.3.0)

NOTE: [PR for decoder exists](https://github.com/rafaelsales/ulid/pull/31)

### [ulid-ruby gem](https://rubygems.org/gems/ulid-ruby) - [abachman/ulid-ruby](https://github.com/abachman/ulid-ruby)

It is providing basic generator(except monotonic generator) and parser.
Major methods can be replaced as below.

```diff
-ULID.generate
+ULID.generate.to_s
-ULID.at(time)
+ULID.at(time).to_s
-ULID.time(string)
+ULID.parse(string).to_time
-ULID.min_ulid_at(time)
+ULID.min(time).to_s
-ULID.max_ulid_at(time)
+ULID.max(time).to_s
```

NOTE: In version before `1.0.2`, timestamps might not be correct value.

1. [Parsed time object has more than milliseconds](https://github.com/abachman/ulid-ruby/issues/3)
1. [Fix to handle timestamp precision in parser](https://github.com/abachman/ulid-ruby/pull/5)
1. [Fix to handle timestamp precision in generator](https://github.com/abachman/ulid-ruby/pull/4)
1. [Released in 1.0.2](https://github.com/abachman/ulid-ruby/compare/v1.0.0...v1.0.2)

---

**This gem is `NOT` providing faster string generators than others.** See also [[Benchmark]] if your system requires severe performance for ID generation.
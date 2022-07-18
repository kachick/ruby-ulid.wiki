### How to run benchmarks for this gem's features

There is some benchmarks

```console
$ rake --tasks | grep 'benchmark'
rake benchmark/core_instance_methods.rb   # Rough benchmark for core_instance_methods.rb
rake benchmark/extra_instance_methods.rb  # Rough benchmark for extra_instance_methods.rb
rake benchmark/generators.rb              # Rough benchmark for generators.rb
rake benchmark/sample.rb                  # Rough benchmark for sample.rb
rake benchmark/sort.rb                    # Rough benchmark for sort.rb
rake benchmark_with_other_gems            # Compare generating String performance with other gems
```

### How to compare with other gem's performance

This runs rough benchmarks

```console
$ rake benchmark_with_other_gems
(Do not use `bundle exec`!)
```

See [#213](https://github.com/kachick/ruby-ulid/pull/213), [215](https://github.com/kachick/ruby-ulid/pull/215) and [217](https://github.com/kachick/ruby-ulid/pull/217)  for further detail

Below is a snapshot results on 2022-07-18 with 0.6.1

```
❯ rake benchmark_with_other_gems
------------------------------------------------------------------------
#### kachick - ruby-ulid(This one)
cd ./benchmark/compare_with_othergems/kachick
bundle install --quiet
bundle exec ruby -v ./generate.rb
ruby 3.1.2p20 (2022-04-12 revision 4491bb740a) [x86_64-linux]
Warming up --------------------------------------
         ULID.encode    13.497k i/100ms
Calculating -------------------------------------
         ULID.encode    131.752k (±13.3%) i/s -    647.856k in   5.014971s
"`ruby-ulid gem (this one) - 0.6.0` generated products: 913897 - sample: [\"01G88KZ6D66KFZ3QZ1ZFKZ330D\", \"01G88KZ1WCYZ6NAXDBT38KWYGF\", \"01G88KZ1S9QGHJD27M9GT6K15Z\", \"01G88KZ6WJ4W55EGZDEHBEKQN2\", \"01G88KZ3W1ECHVN6G5AARA18XH\"]"
bundle exec ruby -v ./parser.rb
ruby 3.1.2p20 (2022-04-12 revision 4491bb740a) [x86_64-linux]
Warming up --------------------------------------
    ULID.decode_time    19.776k i/100ms
Calculating -------------------------------------
    ULID.decode_time    180.260k (±33.6%) i/s -    810.816k in   5.097711s
"`ruby-ulid gem (this one) - 0.6.0` generated products: 1179199 - sample: [2021-04-27 17:27:22.826 UTC, 2021-04-27 17:27:22.826 UTC, 2021-04-27 17:27:22.826 UTC, 2021-04-27 17:27:22.826 UTC, 2021-04-27 17:27:22.826 UTC]"
cd -
------------------------------------------------------------------------
#### rafaelsales - ulid
cd ./benchmark/compare_with_othergems/rafaelsales
bundle install --quiet
bundle exec ruby -v ./generate.rb
ruby 3.1.2p20 (2022-04-12 revision 4491bb740a) [x86_64-linux]
Warming up --------------------------------------
       ULID.generate     9.510k i/100ms
Calculating -------------------------------------
       ULID.generate     85.104k (± 9.7%) i/s -    427.950k in   5.080611s
"`ulid gem - 1.3.0` generated products: 607605 - sample: [\"01G88KZHHFWA9MKZ7CP1VY3FWD\", \"01G88KZNPMCPE05RWQ3G20YX14\", \"01G88KZNDQ065B0KX06XY6F7N3\", \"01G88KZPYXC42YMGBZ48W0GP3Q\", \"01G88KZNMRPZK6B9FCNM3FYEYC\"]"
bundle exec ruby -v ./parser.rb
ruby 3.1.2p20 (2022-04-12 revision 4491bb740a) [x86_64-linux]
"`ulid gem - 1.3.0` does not have parsers yet"
cd -
------------------------------------------------------------------------
#### abachman - ulid-ruby
cd ./benchmark/compare_with_othergems/abachman
bundle install --quiet
bundle exec ruby -v ./generate.rb
ruby 3.1.2p20 (2022-04-12 revision 4491bb740a) [x86_64-linux]
Warming up --------------------------------------
       ULID.generate     7.618k i/100ms
Calculating -------------------------------------
       ULID.generate     68.014k (±10.0%) i/s -    342.810k in   5.093891s
"`ulid-ruby gem - 1.0.2` generated products: 492143 - sample: [\"01G88KZW1YSK8EZNQZZK9D81Q2\", \"01G88KZWC2ZX424X7YNH9K9YHA\", \"01G88KZWM857H1Z0VKA4ECVEFB\", \"01G88KZZ6KCZ6KKZQWW38FK56E\", \"01G88KZVXNSVP47TZ0VYW7ZSHS\"]"
bundle exec ruby -v ./parser.rb
ruby 3.1.2p20 (2022-04-12 revision 4491bb740a) [x86_64-linux]
Warming up --------------------------------------
           ULID.time     6.687k i/100ms
Calculating -------------------------------------
           ULID.time     66.250k (±12.5%) i/s -    327.663k in   5.035046s
"`ulid-ruby gem - 1.0.2` generated products: 453381 - sample: [2021-04-27 17:27:22.826 UTC, 2021-04-27 17:27:22.826 UTC, 2021-04-27 17:27:22.826 UTC, 2021-04-27 17:27:22.826 UTC, 2021-04-27 17:27:22.826 UTC]"
cd -
```

```ruby
irb(main):001:0> Rational(131.752, 85.104).to_f
=> 1.5481293476217335
irb(main):002:0> Rational(131.752, 68.014).to_f
=> 1.937130590760726
irb(main):003:0> Rational(180.260, 66.250).to_f
=> 2.7209056603773583
```


This project does not prioritize the speed. However it actually works faster than others! :zap:⚡ 
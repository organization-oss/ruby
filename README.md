# package-rb

Ruby reference package: a gem library, Minitest tests, and RubyGems release
notes.

## Layout

| Path | Holds |
| --- | --- |
| `lib/` | publishable gem code |
| `test/` | Minitest tests |
| `docs/` | usage and release notes |

## Build

```bash
bundle install
bundle exec rake test
```

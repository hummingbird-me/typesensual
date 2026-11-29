# Changelog

## [Unreleased]

## [1.1.0] - 2026-11-28

- Follow the alias when it moves: searches and document writes made through `Index.collection` are
  now sent to the alias instead of to whichever collection it pointed at when the process first
  used the index. Previously a running process stayed on the old collection after a reindex
  elsewhere, and failed once that collection was deleted
- Add `Collection#lookup_name`, the name or alias a collection is reached by. `Collection#delete!`
  still deletes the collection that was loaded, and `Collection#reload` loads whatever the alias
  points to now
- Test against typesense-ruby 2.x through 5.x and Typesense 27 through 30
- Require `uri`, `time` and ActiveSupport's `blank` extensions explicitly instead of relying on
  them being loaded by other gems

## [1.0.0] - 2024-10-06

- Initial release

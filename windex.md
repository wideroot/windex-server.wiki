# windex
`windex` is a collaborative project (proposal).


## What is it?
`windex-server` is literally a _tracker_ of files. Its purpose is to track files. The server does not store any file, but a file identifier (some hash).

Users can _notify_ to the system they have seen some file `f`.
Additionally, they can associate a `filename`, a `resource identifier`, a `timestamp`, and a flag to indicate if they own `f` at the _commit time_ (they are still in possession of `f`).


## What is it for?
The main purpose is just build a index of file identifiers and track their lifetime (a cyber graveyard/certificate of birth).

Anything is a file: a url is a file, a response of a server to some url is a file, even if different requests produce different responses.
What'd be the system useful is build an ontology of such files.
Such ontology would mainly be populated by programs (daemons, bots, ...) by relating files in tuples like `(f1, f2, f3)` where `f3` is the output of executing `f1 < f2`  (such relation is also a files).
Of course, such ontology could also relate files to resources (such as urls), so even if `f1` cannot be retrieved, maybe `f3` can be retrieved.


## How it works?
There's a client `wix` that allows the users to track their local files a la `git`. You can select what files you'd like to track, ignore some of them.

### Prototype terminology
A _index_ is a sequence (not a tree) of `commits`. A `commit` is a set of `objects`. An `object` references a `file` (which is a pair of `<size, sha2-512>`). Additionally the object may have some metadata associated (`filename`, `resource identifier`, `timestamps`, `ownership`.

The `index` configuration decides what metadata the user wants to publish (neither the client send such data nor the server store them).
A `index` can be `anon` - user relation is not shown.
A `index` can be `hidden` - only the owner see the index (other users will see the objects, but won't be able to see at what index belongs).

The config of an `index` is constant (otherwise changing the config of an `index` would lead to potential privacy issues). If you want to change the config you must create a new `index` with he same name (with probably a different display name).

In `windex-server/models/tables.rb` the field `from_index_id` points to the previous config, if exists, and `root_index_id` to the first one.

### wix example



## FAQ

### Can I retrieve the files?
The server does not provide a way to retrieve the files. However, users can associate a file to a public sub index, which can have associate an email (it's up to the user what data he want publish), so it could provide a way to discover emails that claim to have own a file.


## TODO

### Require an additionally identifier
In the prototype a file can be notified if you know the file identifier, which is public. A user, then, could notify any file. It'd be desirable that only the users that have seen such file could notify them.
If the main file identifier function is `h` we need an additional file identifier `h'` and function `f`, such that given a message `m`, `h(m) = x`, `h'(m) = x'` then `f(x') = x`. Given `x` finding a `x'` should be _hard enough_. 

[1]. If `h` is `<size, sha2-512>` a solution not requiring additional computations, is define `h'` as the state of the blocks of calculating `sha2-512` for the file, at some stage (depending of the size).

[1] Is there a secure cryptography way to do so...?
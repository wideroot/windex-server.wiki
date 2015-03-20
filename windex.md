# windex
`windex` is a collaborative project (proposal).


## What is it?
`windex-server` is literally a _tracker_ of files. Its purpose is to track files. The server does not store any file, but a file identifier (some hash).

Users can _notify_ to the system they have seen some file `f`.
Additionally, they can associate a `filename`, a `resource identifier`, a `timestamp`, and a flag to indicate if they own `f` at the _commit time_ (they are still in possession of `f`).


## What is it for?
The main purpose is building a index of file identifiers and track their lifetime (a cyber graveyard/certificate of birth).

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

### wix
`wix` is a `windex-client` that works quite similar to `git`.
```
$ wix init --user test --name test --display-name test
Created sub local index at `/home/aleixfdz/dev/wideroot/wix'.
$ touch file
$ wix add file
$ echo . >> file
$ wix add file
$ wix status
Files to be committed:

    added:    ./file   #2
    notify:   ./file   #1

Files not staged for commit:
Untracked files:

    ./Rakefile
    ./wix.gemspec
    ./file2
    ./Gemfile.lock
    ./README.md
    ./test.sh
    ./bin/wix
    ./Gemfile
    ./lib/wix.rb
    ./lib/wix/version.rb
    ./lib/wix/functions.rb
    ./lib/wix/tables.rb
    ./lib/wix/models.rb
    ./lib/wix/config.rb

$ wix commit -m "First commit"
$ wix -v push -p 4567
Pushing sub local index test/test ...
Enter password: 
Pushed sub local index test/test
$ wix -v debug r1
2015-03-20 14:52:32 +0100 r1
First commit

./file
  a #2
      mtime    2015-03-20 15:52:24 +0100
      ctime    2015-03-20 15:52:24 +0100
      size     2
      sha2_512 dd4f520768dafe6990081e74c73c7adff8bdde7f831aa9ea6b8de15d3ed53c7b04eaf15cb332f4ff3b55966b75612bd5c2dd5ca62139eee58470a7f5d59bb62f
  ra #1
      mtime    2015-03-20 15:52:12 +0100
      ctime    2015-03-20 15:52:12 +0100
      size     0
      sha2_512 cf83e1357eefb8bdf1542850d66d8007d620e4050b5715dc83f4a921d36ce9ce47d0d13c5d85f2b0ff8318d2877eec2f63b931bd47417a81a538327af927da3e
```
Note that added files are always notified (even if are deleted afterwards). A file is identify by its content, no by its path.

## FAQ

### Can I retrieve the files?
The server does not provide a way to retrieve the files. However, users can associate a file to a public sub index, which can have associate an email (it's up to the user what data he want publish), so it could provide a way to discover emails that claim to have own a file.


## TODO

### Require an additionally identifier
In the prototype, a file can be notified knowing only the file identifier, which is public. A user, then, do not need to own the file (or know someone who owns the file) in order to add it to one of your indices.
Maybe, it'd be desirable that only the users that have seen such file could notify them.

If the main file identifier function is `h` we need an additional file identifier `h'` and function `f`, such that given a message `m`, and let `x = h(m)`, `x = h'(m)'` then exists a `f` such that `f(x') = x` and given `x` finding a `x'` should be _hard enough_. [1]

One could define `h'`, for any hash function `h`, as the state of calculating `h`, at an stage s (where s depends on the size file). It's not secure, but you don't need additional computations, and it's not expensive to verify.

[1] Is there a secure cryptography cheap way to do so...? If I'm not missing something, given a secure hash function `f` performing `x` rounds, defining `h` as `f(2*x)` and `h'` ad `f(x)` would be ok.
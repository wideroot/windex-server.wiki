A distributed frame-based prototype-based ontology using json.

# _frame-based_

# _json_
A instance looks like
```
{ id: Integer
, name: String
, version: [Integer, Integer, Integer]
, frame: {_type: 'reference', id: Integer [, version: String]}
, slots: Object
}
```

# _distributed_
`git` is used as DB, using a hierarchical structure `Instance/<superframe>/.../<superframe>/<frame>/<name>/<id>-<version>.json`
```
Instance/instance
Instance/space
Instance/Space/frame
Instance/entity
```

# How to populate
Example ruby script.

# _prototype-based_

# TODO
Add `extends: [{name: , reference:}, ...]` field to instance.
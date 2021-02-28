To better understand the Menmos query syntax, be sure to take a look at the [Metadata Structure](https://github.com/menmos/menmos/wiki/Metadata-Structure) first.

## Features
* Query tags & key/value fields
* Arbitrary conjunction, disjunction and negation
* Query for the existence (or the absence) of _some_ value for a given field

## Tag Queries
Querying for a tag is very simple, simply pass the tag value
```
favorites
```

If the desired tag value has multiple words, simply quote the tag value like so:
```
"some multi-word tag"
```

## Key/Value Queries
Querying for a key-value field is also very straightforward. The key and the value need to be separated by an equal sign.
```
extension=png
```

Similar to tags, if the desired value has multiple words, quotes can be used:
```
client="Acme Corporation"
```

## Disjunction, Conjonction and Negation
Like in many programming languages, disjunction is expressed through the `||` operator, conjunction through the `&&` operator, and negation through the `!` operator. The following examples should illustrate how these operators can be used together.

### Get all favorite images
```
favorites && filetype=image
```

### Get all PNGs and JPGs
```
filetype=png || filetype=jpg
```

### Get all non-work files
```
!work
```

## Querying for key existence
To extract all files that have _some_ value for a given key, prefix the key by `@`. 

```
@extension    # Returns all files with an extension
!@extension   # Returns all files without an extension
```

## Complex Queries
Like in most programming languages, these expressions can be nested arbitrarily to create more complex queries
```
client="Acme Corporation" && favorites && (extension=jpg || extension=png)
```
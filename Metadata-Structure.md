## Tags
Tags are the simplest form of metadata supported by Menmos files. They are used for attaching a single value to a file.

For example, tags are a great for representing concepts like `favorites`, or to add specific keywords to files.

While tags _could_ be used to represent associative attributes (like a file's extension) by adding tags like `extension=jpg` and `extension=png`, this solution is inelegant, because it doesn't allow the user to list all possible values for a given attribute (e.g. list all file extensions). If you require associative attributes, you'd be better off using **Key-Value Fields**.

### JSON Metadata Example
```json
{
  "name": "My Document",
  "blob_type": "File",
  "metadata": {},
  "tags": ["favorites", "work"],
  "parents": [],
  "size": 235
}
```

## Key-Value Fields
As the name implies, key/value fields are pairs of values associated with a file. Contrary to tags, these are best used for representing associative values, like a file extension, or the name of the client the file was for, etc.

**Note:** A file can only store a single value for a given key.

### JSON Metadata Example
```json
{
  "name": "My Document",
  "blob_type": "File",
  "metadata": {
    "extension": "docx",
    "client": "Acme Corporation"
  },
  "tags": [],
  "parents": [],
  "size": 235
}
```
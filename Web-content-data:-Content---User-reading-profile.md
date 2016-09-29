# Content

## Meta data

Each line contains item id (iid), title, category and keyword.
```
iid, title, category, keyword
```

## Content data

Content data is json array
```
[
{"iid":0, "content":"content of iid 0"},
{"iid":0, "content":"content of iid 1"},
...
]
```

# User profile

Each line starts with user id (uid), next are pairs of {timestamp, item id}, they describe when user reads those contents.
```
uid, timestamp1, iid1, timestamp2, iid2, ...
```
We release a sample of website data, it contains web content and user reading behavior. We hope this data will help your research or experiment.

Any problem of dead link, bad data format, please send report to datanee.com@gmail.com or tunghatt@gmail.com.

# Content

## Meta data

Each line contains item id (iid), title, category and keyword.

Title, category and keyword contain no tab or end of line character.
```
iid, title, category, keyword
```

## Content data

Each line contains item id (iid) and its content (content contains no tab or end of line character).

We release two versions of this data. One for original content and one for segmented content.

### Plain content
```
iid, content
```

### Segmented content
```
iid, segmented_content
```

# User profile

Each line starts with user id (uid), next are pairs of {timestamp, item id}, they describe when user reads those contents.
```
uid, timestamp1, iid1, timestamp2, iid2, ...
```
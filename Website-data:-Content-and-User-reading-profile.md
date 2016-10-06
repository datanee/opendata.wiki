We release a sample of website data, it contains web content and user reading behavior. We hope this data will help your research or experiment.

Any problem of dead link, bad data format, please send report to datanee.com@gmail.com or tunghatt@gmail.com.

# Structure and data
```
item_content  : content with ID and text
item_metadata : metadata of content
user_profile  : define what content user read
```

## Download

### Pack 1. Website [otoxemay.vn](http://www.otoxemay.vn/)

#### Data Sept 6 - Oct 6, 2016. Plain text version.

 - [Download](https://github.com/datanee/storage001/raw/master/2016_09_06-2016_10_06/otoxemay.vn_item_content.gz) item content data

 - [Download](https://github.com/datanee/storage001/raw/master/2016_09_06-2016_10_06/otoxemay.vn_item_metadata.gz) item metadata data

 - [Download](https://github.com/datanee/storage001/raw/master/2016_09_06-2016_10_06/otoxemay.vn_user_profile.gz) user profile data

#### Data Sept 6 - Oct 6, 2016. Segmented text version.

 - [Download](https://github.com/datanee/storage001/raw/master/2016_09_06-2016_10_06/otoxemay.vn_item_content_tokenized.gz) item content segmented data

 - [Download](https://github.com/datanee/storage001/raw/master/2016_09_06-2016_10_06/otoxemay.vn_item_metadata_tokenized.gz) item metadata segmented data

 - [Download](https://github.com/datanee/storage001/raw/master/2016_09_06-2016_10_06/otoxemay.vn_user_profile.gz) user profile data

# Data format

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

## Meta data

Each line contains item id (iid), title, category and keyword.

Title, category and keyword contain no tab or end of line character.

### Plain text metadata
```
iid, title, categories, keywords
```

### Segmented metadata (title and keyword)
```
iid, segmented_title, segmented_categories, segmented_keywords
```

# User profile

Each line starts with user id (uid), next are pairs of {timestamp, item id}, they describe when user reads those contents. Timestamp is in millisecond.
```
uid, (timestamp1, iid1), (timestamp2, iid2), ...
```
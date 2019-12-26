- Base URL: `https://<hostname>/reader/api/0/`
- Queries:
  - `ot`: 
  - `n`: 500, 1000

 stream/contents/feed/<feedID>?client=<client>&comments=false&likes=false<queries>&ck=<timestamp>&output=json

### OpenReader calls in OpenReader class
- `*LoginBaseURL = @"https://%@/accounts/ClientLogin?accountType=GOOGLE&service=reader"`
- `*ClientName = @“ViennaRSS”`
- `inoreaderAdditionalHeaders = @{@"AppID": @"1000001359”, @"AppKey": @"rAlfs2ELSuFxZJ5adJAW54qsNbUa45Qn”}`
- `APIBaseURL = [NSString stringWithFormat:@"https://%@/reader/api/0/", openReaderHost]`

### Calls
- `https://<host>/reader/api/0/edit-tag`
  - Method: `POST`
  - Header:
    - <authenticated request>
    - `a=user/-/state/com.google/read` or `r=user/-/state/com.google/read`
    - `async=true`
    - `i=<article guid>`
- `https://<host>/reader/api/0/edit-tag`
  - Method: `POST`
  - Header:
    - `Content-Type=application/x-www-form-urlencode`
    - `T=<token>`
    - `a=user/-/state/com.google/starred` or `r=user/-/state/com.google/starred`
    - `async=true`
    - `i=<article guid>`

### Misc
- RefreshManager depends on OpenReader:
  - `-refreshFeed:withLog:shouldIgnoreArticleLimit:`
- OpenReader depends on RefreshManager:
  - `MA_Refresh_GoogleFeed`
  - `-addConnection:`
  - `-addConnection:completionHandler:`
  - `-suspendConnectionsQueue`
  - `-resumeConnectionsQueue`
  - `-refreshFavIconForFolder:`

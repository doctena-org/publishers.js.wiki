## Introduction

The doxter Practice API is a service that returns information about doctor practices using HTTP requests. The service is accessed as an HTTP request and returns JSON only. The Pratice API uses a doxter ID to uniquely identify a practice.

### Authentication

The doxter Places uses BASIC AUTH to authenticate valid consumers. Contact Doxter to receive your credentials.


## Practice Search

A Practice Search returns a list of practices along with summary information about each practice.

A Nearby Search request is an HTTP URL of the following form:

```
GET https://www.doxter.de/api/practices/v1/search.json?parameters
```

**Optional parameters**

_(token explanation take verbatim from google calendar api)_

- `syncToken` - Token obtained from the nextSyncToken field returned on the last page of results from the previous request. It makes the result of this list request contain only entries that have changed since then. All events deleted since the previous list request will always be in the result set

- `pageToken` - Token specifying which result page to return. Optional.
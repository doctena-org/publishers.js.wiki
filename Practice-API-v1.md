## Introduction

The doxter Practice API is a service that returns information about doctor practices using HTTP requests. The service is accessed as an HTTP request and returns JSON only. The Pratice API uses a doxter ID to uniquely identify a practice.

### Authentication

The doxter Places uses BASIC AUTH to authenticate valid consumers. Contact Doxter to receive your credentials.


## Practice Search

A Practice Search returns a list of practices along with summary information about each practice.

A Nearby Search request is an HTTP URL of the following form:

```
https://www.doxter.de/api/practices/v1/search.json?parameters
```
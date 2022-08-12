# API

## GET /
Redirect to /search

## GET /search
Search or home page.
- e - comma separated list of search engines
- f - format (json/html)
- t - search type (web/image/autocomplete)
- q - search query
- p - page of search results

## GET /proxy
Proxy webpage.
- url - url to proxy

## GET /getVersion
Get Searchbit version.

## GET /clearCookies
Clear all cookies (may fix errors).

## GET /settings
Settings page.

## POST /settings
Set settings in cookies.
Send url encoded form with each key containing path in json config.


***

There aren't any CSRF protections!
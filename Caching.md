To enable offline use, MyWebstrates can per webstrate cache all requests to external resources such as images or libraries.
To enable caching for a specific webstrate call:
```javascript
webstrate.cache.enable()
```

To disable caching for a webstrate:
```javascript
webstrate.cache.disable()
```


To see a list of cached files:
```javascript
webstrate.cache.cached
```

To remove a file from the cache:
```javascript
webstrate.cache.remove(url)
```

**NB:** Be careful not to cache webstrates that, e.g., make continuous requests to an API.
BIGSI uses `hug` to provide an API layer.

### Local server
To run your own local server simply run
```
hug -f bigsi/__main__.py
```

To test
```
curl http://localhost:8000/search?seq=ACACAAACCATGGCCGGACGCAGCTTTCTGA
```
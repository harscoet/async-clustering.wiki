# Options

| Option       | Default           | Description      |
|--------------|-------------------|------------------|
| cwd          |  path.join(__dirname, '..', '..', '..') | Root of queue dir |
| dir          |  queue      |                  | 
| id           |  Date.now()       |                  |
| concurrency  |  os.cpus().length |                  |
| clear        |  true             |                  |
| reset        |  true             |                  |
| data         |  true             | Return concatenation of all returned data                 |
| flat         |  false            |                  |
| extraSpaces  | false             |                  |
# Options

| Option       | Default           | Description      |
|--------------|-------------------|------------------|
| cwd          |  path.join(__dirname, '..', '..', '..') | Root of queue dir |
| dir          |  queue      |                  | 
| id           |  Date.now()       |                  |
| concurrency  |  os.cpus().length |                  |
| clear        |  true             |                  |
| reset        |  true             |                  |
| data         |  true             | Return in callback concatenation of all returned data, format : Array(Array1, Array2...) |
| flat         |  false            | Format of data in callback is a simple Array |
| extraSpaces  | false             |                  |
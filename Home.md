# Options

| Option       | Default           | Description      |
|--------------|-------------------|------------------|
| cwd          |  path.join(__dirname, '..', '..', '..') | Root of queue dir |
| dir          |  queue      |                  | 
| id           |  Date.now()       |                  |
| concurrency  |  os.cpus().length |                  |
| clear        |  true             |                  |
| reset        |  true             |                  |
| data         |  true             | Push all data returned by worker in an array and return it in the callback, format : Array(Array1, Array2...) |
| flat         |  false            | Format of data in callback is now a simple Array (concat all values) |
| extraSpaces  | false             | Allow extra spaces in worker code                 |
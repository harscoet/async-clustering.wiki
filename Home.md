# Options

| Option       | Default           | Description      |
|--------------|-------------------|------------------|
| cwd          |  path.join(__dirname, '..', '..', '..') | Root of queue dir |
| dir          |  queue      | The dirname where to store the worker files                 | 
| id           |  Date.now()       | The id of your queue to store the worker files                 |
| concurrency  |  os.cpus().length | The maximum number of worker                 |
| clear        |  true             | When queue is drained, all worker files are removed                 |
| reset        |  true             | When queue is drained, all data of progress is reset                  |
| data         |  true             | Push all data returned by worker in an array and return it in the callback, format : Array(Array1, Array2...) |
| flat         |  false            | Format of data in callback is now a simple Array (concat all values) |
| extraSpaces  | false             | Allow extra spaces in worker code                 |
# Queue
```node
var async = require('async-clustering'),
    queue = async.clusterQueue();

// Test 1
queue.push(function () {
  console.log('Hello world - exit task with process');

  setTimeout(function () {
    process.send(null);
    process.exit();
  }, 10000);
});

// Test 2
var nameFunction = function (next) {
  console.log('Hello world - exit task with simple callback');

  setTimeout(function () {
    return next();
  }, 2000);
};

queue.push(nameFunction);

// Test 3
queue.push({
  context: {
    limit: 2000,
    offset: 4000
  },
  action: function (context, next) {
    console.log('context is', context);

    setTimeout(function () {
      return next();
    }, 300);
  }
});

// Test 4
queue.push({
  context: {
    limit: 2000,
    offset: 4000
  },
  action: function (context, next) {
    console.log('Return data treated to master');

    setTimeout(function () {
      return next([1,2,3]);
    }, 5000);
  }
});

// Test 5
queue.push({
  context: {
    limit: 2000,
    offset: 4000
  },
  action: function (context, next) {
    console.log('Return data treated to master 2');

    setTimeout(function () {
      return next([4,5,6]);
    }, 2000);
  }
});

queue.on('progress', function (progress) {
  console.log('progress', progress);
});

queue.on('data', function (data) {
  console.log('data', data);
});

//Callback
queue.on('drain', function (data) {
  console.log('data', data);
});
```

# Batch
```node
var config = {
  mongoUri: 'mongodb://localhost:27017/database'
};

require('mongodb').MongoClient.connect(config.mongoUri, function (err, db) {
  db.collection('mycollection').count(function (err, count) {

    var clusterBatch = async.clusterBatch(count, {
      packet: 10000,
      context: { config: config }
    }, function (context, next) {
      require('mongodb').MongoClient.connect(context.config.mongoUri, function (err, db) {
        db.collection('activities').find({}, {
          limit: context.meta.packet,
          skip: context.meta.start
        }).toArray(function (err, activities) {

          //Tread data activities
          //console.log(activities);

          db.close();
          return next();
        });
      });
    });

    clusterBatch.on('progress', function (progress) {
      console.log(progress);
    });

  });
});
```
## Overview

A Node.js application runs in a single thread. This design makes it hard for a Node.js application 
to utilize all cores available on a multi-core system. Cluster support in Node.js, and in turn Blueprint.js,
allows a Blueprint.js application to utilize all cores on a multi-core system.

## Location

Not applicable

## Usage

Turn on cluster support via `app.config.js` file.

```javascript
// app.config.js

module.exports = {
  cluster: true
}
```

This will turn on cluster support. The Blueprint.js application will fork `N` processes
where `N` is the number of CPUs on the host system.

If you want to control the number of forked processes in the cluster, then set `cluster`
to an integer greater than 0.

```javascript
// app.config.js

module.exports = {
  cluster: 8
}
```

If the number is greater than the number of CPUs available on the host system, 
then the Blueprint.js application will generate a warning message.

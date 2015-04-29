# Using io.js.

You'll need [io.js](https://github.com/iojs/io.js) installed. So, [please do it](https://iojs.org/en/index.html).

## Dependencies

You'll need to install globally the following modules:

- istanbul;
- mocha;
- babel;
- gulp-cli.

 
```

$ npm i -g istanbul mocha babel gulp-cli

```

## Starting the server

```

$ npm start

```

By doing so, you'll be able to use [most of the things from ES6 (thanks to Babel)](https://github.com/babel/babel) in the server.

And then, watch on the files change so the browser is automatically refreshed:

```

$ gulp watch

```

# Testing

```

$ npm run test-server

```
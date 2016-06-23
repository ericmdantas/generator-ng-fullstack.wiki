Here are some of the most common issues we are aware of that people run into.

#### Do you suggest any IDE for development?

Not really. Chose the one you like the most and speeds up the development of your app. I personally use Atom, but there are other great ones out there.

#### I'm working with typescript in the server and I can't run the app. I keep getting multiple errors.

Make sure you run `typings install` before doing anything else. And then you can run `tsc`, `npm run dev`, `npm start` and so on.

#### I'm working with Angular2 in the client and I can't run the app. I keep getting multiple errors.

Since Angular2 is using Typescript, you'll also have to run `typings install` before compiling your code.

#### I can't connect to MongoDB. What is wrong?

Before running the app, run in a separate terminal `mongod` to get MongoDB started.

#### I chose Angular2 and I can't run npm run build-dist, the tasks are failing.

Since Angular2 is in constant change, it's a bit rough to keep up with the test changes, so you'll end up running into https://github.com/ericmdantas/generator-ng-fullstack/issues/101. To be able to run the distribution build with Angular2, make sure you comment the test line in `tasks/client/build.js`.

#### I see you have a HTTPS option, should I trust the certs being used?

No. You should have your own certs. The ones used in this generator are meant to help you setup the enviroment for secure development, like setting cookies in secure mode, and this kind of protection. It also helps you to setup HTTP/2 stuff.

#### I made enough changes, my app is ready to be deployed. What do I do now?

We have a session about deployment for Heroku, [take a look](https://github.com/ericmdantas/generator-ng-fullstack/wiki/Deploying-to-Heroku).
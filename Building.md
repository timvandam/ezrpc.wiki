# Building (experimental since 1.4.0)
When working on an application I encourage you to make the transition between one microservice and another as small as possible. Using `server.module.exports` and `require('./clientSetup')`, where clientSetup exports `client.methods` should make for a project where all microservices are mixed together. I believe that this mix of microservices and your main application makes it easier to expand your project without having to remember which microservices connect to which.

While this mix of microservices makes it easier to develop your application, it makes deploying significantly more difficult, as you have to remember which file starts which microservice, etc.

To solve this caveat to the beforementioned approach `ezrpc` offers a CLI build tool that will build all you seperate microservices with only the files needed to run that specific microservice. A package.json with the required `node_modules` is also automatically generated, along with an optional `.env` file containing environment variables used in that specific microservice. This should make it much easier to deploy your application.

For the CLI to be able to build your microservices, you will need to tell it which files are entrypoints for your microservices/processes. You do this by placing a comment like this on the very first line of such files: `/* ezrpc-microserviceName */`.

The CLI will detect these files and build their microservices into a folder with the name `microserviceName`

When installing `ezrpc` locally the CLI will be located in `node_modules/.bin/ezrpc`, when installing globally you can call `ezrpc` right off the bat.

The command for building is `ezrpc build`. All options can be viewed in the CLI itself
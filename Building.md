# Building (experimental since 1.4.0)
When building an application with microservices there are two ways of doing it:
1. Building each microservice in a seperate environment
2. Building all your microservices in the same environment

Both are possible when using `ezrpc`. The second option can make it difficult to deploy each microservice, but `ezrpc` makes this easy to do with the CLI tool that was added in 1.4.0. This CLI tool will create a folder for each micro service with only the files they need & will generate an appropriate package.json.

The CLI is located in `/node_modules/.bin/ezrpc` when installing locally, and is available anywhere in your terminal when installing globally.

## Usage
`ezrpc build [options]`

## Options
```
-s, --source [source]            the source folder of your application (default: "src")
-d, --destination [destination]  where to build to (default: "build")
-p, --package [package file]     which package.json file to use to get dependency versions (default: "package.json")
-m, --modules [node_modules]     where to look for node_modules (default: "node_modules")
-e, --env                        when used will generate a .env with all encountered environment variables
-h, --help                       display help for command
```

## Example
https://github.com/timvandam/ezrpc-build-example

## Prerequisites
- The CLI uses fs.promises. Please make sure your node version supports it. It has been confirmed to work with **Node v13.12.0**
- For the CLI to be able to build your microservices, you will need to tell it which files are entrypoints for your microservices/processes. You do this by placing a comment like this on the very first line of such files: `/* ezrpc-microserviceName */`.
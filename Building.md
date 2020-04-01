# Building (experimental since 1.4.0)
When building an application with microservices it is recommended to build your microservices in the same location as the rest of your project. While `ezrpc` makes this easy to do, it can cause difficulty when deploying. To resolve this you can use the CLI tool that was added in 1.4.0.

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
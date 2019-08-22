## Rationale

When configuring your microservices, you want to be able to change the settings _without_ having to re-deploy your applications. This is typically done with environment variables, and that is why most node.js projects use something like `dotenv` to configure their projects.

That works great, except you run into a couple of problems as your project scales up:
1. Normally you only "inject" environment variables via the `.env` file, but how do you support multiple environments (staging/test/development/production)?
2. Typically there's only one entry point for the `dotenv` module - in the `app.js` file. But how can you ensure that the right environment variables are loaded even from CLIs (such as `knex`)?
3. `dotenv` only ingests from one file, so how do you configure "defaults"? And if you have a `.env.example` file, how do you "sync" the settings from one file to another as they are updated?
4. Environment variables are great for strings, but how do you support numbers/booleans/etc?
5. Perhaps most importantly, configuring all of your app's dependencies becomes tricky when you can only have key-pair variables, especially for modules that require you to inject an "options" object, often hierarchical in nature.

## The Stack

- `nconf` for hierarchical configuration using different sources - JSON files, command line arguments, environment variables, etc.
- `yamljs` because writing YAML is so much easier than writing JSON

## Sources and Priorities

- nodemon/jest/pm2/heroku
- env yaml files
- env/argv
- schema/relations/acl

## Formatting

- jsonschema/yaml/etc

TODO: aws
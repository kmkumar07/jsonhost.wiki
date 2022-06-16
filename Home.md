## Guidelines

### General
1. Functions and classes should be small
1. Each class should capture one concept
1. Identify large classes and break them apart based on functionality
1. Larger classes could be broken up and placed in a related namespace/module instead
1. Each function should just do one thing
1. Identify if function attempts to do more than one thing, then break it up into smaller functions
1. Names of functions should be clear and verbose. Need to be able to infer what function will do just by its name
1. Reference and adhere to framework first when implementing anything
1. If framework doesn’t support what you are trying to do then develop custom solution

### TypeScript
1. **UpperCamelCase** for class names
1. **lowerCamelCase** for variables, constants, functions
1. `let` and `const` for variable declarations, don’t use `var`
1. use `===` operator for strict equality comparisons, don’t use `==`
1. Variables should define data type, avoid `any` if possible (Some cases it may be required)

### RedisGraph
1. Node names in **UpperCamelCase**
1. Edge names in **UPPER_SNAKE_CASE**
1. Use `uuid` for Node unique identifiers and should have attribute name of `<nodeName>Id` where `<nodeName>` is name of the Node
1. Node and Edge property attributes in **lowerCamelCase**

## Project Guidelines

### Naming Conventions
1. Class Naming: PascalCasing. for eg 'AppController'.
1. Suffix Class Name with Appropriate Word for eg 'AppController', 'AppService', 'UserEntity' here Controller, Service, Entity indicating scope of class.
1. Function Naming: camelCasing. for eg 'getSentryTransport'.
1. Variable Naming: camelCasing. for eg 'isUserExists'.
1. Constants Declared inside Constants folder: CAPITALIZE for eg 'TYPES'
1. Folder Naming: kebab-case for eg: 'redis-graph-orm'.
1. File Naming: caterpillar.case for eg: 'app.controller'

### Important Notes
1. Only Add Global Dependencies in AppModule, otherwise use respective module for dependency injection.
1. Do not use redisgraph.js module inside backend microservice directly, always write db querries in RedisGraphORM only.
1. DTO is not optional it should be there with every request.
1. Use logger where ever it is required.
1. Swagger documentation for REST API's are not optional.
1. Unit test cases for Services, Controllers, Resolvers are not optional, test cases should include 2 scenarios of every test case i.e negative & positive.
1. Do not modify any existing Custom Global Shared class without having internal discussion with the class author in advance.
1. Always use Amazon Secret Manager to keep secrets, keys, passwords and other sensitive information.
1. Use .local.env file to keep environment variables for your respective project/app.
1. Do not modify any tsconfig, eslint rules, prettier, .gitignore or any other config file without prior approval from product owner.
1. Comments are not Optional across the project, it should be there with clear description of your work.
1. Always use index.ts of every folder to export possible members of the folder.

### Important Commands
1. Install Docker Desktop, DAPR on your machine.

### Conventions and Rules 
The following conventions and rules have been preconfigured for the project. These have been set as part of tsconfig, eslint and prettier rules:

1. "sourceMap": true,
1. "declaration": false,
1. "emitDecoratorMetadata": true,
1. "experimentalDecorators": true,
1. "importHelpers": true,
1. "skipLibCheck": true,
1. "skipDefaultLibCheck": true,
1. "strictNullChecks": true,
1. "noImplicitAny": true,
1. "noUnusedLocals": true,
1. "allowUnreachableCode": false,
1. "noImplicitThis": true,
1. "resolveJsonModule": true,
1. "esModuleInterop": true,
1. "allowSyntheticDefaultImports": true,
1. "strictFunctionTypes": true,
1. "noUnusedParameters": true,
1. "no-console": true,
1. "no-unreachable": true,
1. "no-unused-vars": true,
1. "no-empty-function": true,
1. "no-var": true,
1. "eqeqeq": true,
1. "camelcase": true,
1. "singleQuote": true,
1. "semi": true,
1. "trailingComma": "none",
1. "arrowParens": "always",
1. "tabWidth": 2,
1. "endOfLine": "lf",
1. "printWidth": 140,
1. "bracketSpacing": true,
1. "bracketSameLine": true

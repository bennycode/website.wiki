# Initial Setup

## Getting Started on Heroku
1. https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction
1. https://blog.heroku.com/europe-region
1. https://devcenter.heroku.com/articles/buildpacks
1. https://devcenter.heroku.com/articles/procfile

```bash
heroku create --region eu --buildpack heroku/nodejs
git push heroku master
heroku ps:scale web=1
heroku open
```

**Good to know**

Heroku has environment detection when executing `git push heroku master`.

Results:
> -----> Node.js app detected
> Detected package-lock.json: defaulting npm to version 5.x.x

## Setup Continuous Deployment

### Manual Deployment to Heroku (with Git)
- https://devcenter.heroku.com/articles/git#deploying-code

```
git remote add heroku https://git.heroku.com/vast-tundra-27793.git
git pull heroku master
git push heroku master --force

git commit --allow-empty -m "Trigger notification"
git push -f heroku the_branch_i_changed:master
```

### Automatic Deployment to Heroku (with Heroku)
- https://devcenter.heroku.com/articles/github-integration

### Deployment to Heroku (with Travis CI)
- https://devcenter.heroku.com/articles/platform-api-quickstart#authentication
- https://docs.travis-ci.com/user/deployment/heroku/

```bash
travis init
travis encrypt YOUR_TOKEN_HERE --add deploy.api_key
```

## Reusable Server Setup

## Adding TypeScript

## Adding Linter

## Adding Tests

## Adding Code Coverage

## Manage environment variables across platforms
- https://devcenter.heroku.com/changelog-items/688

## Code Cleanup
- [How to use classes in Node.js](https://www.youtube.com/watch?v=b4GPyuqBsuA)
- [Routing](http://expressjs.com/en/guide/routing.html)

## Testing
- [Getting Started with Node.js and Jasmine](https://semaphoreci.com/community/tutorials/getting-started-with-node-js-and-jasmine)

## Code Coverage
- https://github.com/wireapp/wire-webapp-cbor/commit/756003299317246f8ec40c95bf6d25d82f2bf56d

## Base Directory
- https://www.abeautifulsite.net/determining-your-apps-base-directory-in-nodejs

## React Setup
- https://github.com/isomorphic-dev-js/chapter2-a-sample-isomorphic-app
- https://scotch.io/courses/getting-started-with-react
- https://github.com/scotch-io/react-weather-app

## React Dead Simple

### Minimal Working Example

**src/main/frontend/index.js**

```js
import React from 'react';
import {render} from 'react-dom'

const props = {
  name: 'Bob',
  style: {color: 'red'}
};
const element = React.createElement('p', props, `Hello, ${props.name}!`);
const target = document.getElementById('root');

render(element, target);
```

**package.json**

```json
"babel-core": "6.26.0",
"babel-loader": "7.1.2",
"babel-preset-es2015": "6.24.1",
"babel-preset-react": "6.24.1",
"react": "15.6.1",
"react-dom": "15.6.1",
"webpack": "3.5.5"
```

**webpack.config.js**

```js
module.exports = {
  entry: './src/main/frontend/index.js',
  output: {
    path: `${__dirname}/src/main/public/js`,
    filename: 'index.js'
  },
  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        loader: 'babel-loader'
      }
    ]
  }
};
```

**.babelrc**

```js
{
  "presets": [
    "es2015",
    "react"
  ]
}
```

**src/main/public/index.html**

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Demo</title>
    <link rel="shortcut icon" href="data:image/x-icon;" type="image/x-icon" />
    <style>
    </style>
  </head>
  <body>
    <div id="root"></div>
    <script src="./js/index.js"></script>
  </body>
</html>
``` 

### ...

**webpack.config.js**

```
  module: {
    rules: [
      {
        test:  /\.(jsx?)$/,
        exclude: /node_modules/,
        loader: 'babel-loader'
      }
    ]
  }
```

**src/main/frontend/index.js(x)**

```js
import React from 'react';
import {render} from 'react-dom'
import App from './components/App.jsx';

const target = document.getElementById('root');

render(<App name="Bob" />, target);
```

**src/main/frontend/components/App.jsx**

```js
import React from 'react';

class App extends React.Component {
  render() {
    return <p>Hello, {this.props.name}!</p>;
  }
}

export default App;
```

## Redux setup
- http://redux.js.org/docs/basics/ExampleTodoList.html
- https://www.youtube.com/watch?v=QLujoPbqnOs
- https://medium.com/@rajaraodv/step-by-step-guide-to-building-react-redux-apps-using-mocks-48ca0f47f9a
- https://github.com/isomorphic-dev-js/chapter2-a-sample-isomorphic-app/blob/redux-complete/src/action-creators.es6

## Node on Heroku
- https://devcenter.heroku.com/articles/node-best-practices
- `"postinstall": "if [ $BUILD_ASSETS ]; then npm run build-assets; fi"`

## Material Design
- https://material-ui-1dab0.firebaseapp.com

## Datenbank
- [Getting Started with Node, Express and Postgres Using Sequelize](https://scotch.io/tutorials/getting-started-with-node-express-and-postgres-using-sequelize)
- [Running Migrations with Knex](https://alexzywiak.github.io/running-migrations-with-knex/)
- [What are Migrations](http://www.dancorman.com/knex-your-sql-best-friend/)
- https://blog.ragingflame.co.za/2014/12/16/building-a-simple-api-with-express-and-bookshelfjs

### Knex

**knexfile.js**

```js
module.exports = {
  development: {
    client: 'sqlite3',
    connection: {
      filename: `${__dirname}/development.db3`,
    },
    migrations: {
      tableName: 'knex_migrations',
      directory: `${__dirname}/migrations`
    },
    seeds: {
      directory: `${__dirname}/seeds`
    },
    useNullAsDefault: true,
  }
};
```

**Sample code**

```js
const knex = require('knex');
const knexConfiguration = require('./knexfile');

const objection = require('objection');
const Model = objection.Model;

const connection = knex(knexConfiguration.development);
Model.knex(connection);

const User = require('./models/user');

Promise.resolve()
  .then(() => User.query().insert({firstName: 'Alice'}))
  .then(() => User.query().insert({firstName: 'Bob'}))
  .then(() => User.query())
  .then(users => console.log(`There are ${users.length} users in total.`))
  .catch(error => console.error(error.message, error));
```

**User.js**

```js
const Model = require('objection').Model;

class User extends Model {
  static get tableName() {
    return 'users';
  }
}

module.exports = User;
```

**migration.js**

```js
exports.up = (knex, Promise) => {
  return Promise.all([
    knex.schema.createTable('users', (table) => {
      table.string('firstName');
    })
  ]);
};

exports.down = (knex, Promise) => {
  return Promise.all([
    knex.schema.dropTable('users')
  ]);
};
```

```bash
npm install --save knex sqlite3
# Create knexfile.js
knex init
# Create migration 
knex migrate:make [somenamehere]
# Execute migration
knex migrate:latest
# Rollback migration
knex migrate:rollback
```

**Call to actions**
1. Create `knexfile.js`
2. Create initial migration (needs manual JavaScript coding to fill in `exports.up` & `exports.down`)
3. Execute migration (to create database structure)
4. Run sample code

#### Empty migration

```javascript
exports.up = (knex, Promise) => {
  return Promise.all([

  ]);
};

exports.down = (knex, Promise) => {
  return Promise.all([

  ]);
};
```

#### Working with Knex docu

Docu: `latest — knex.migrate.latest([config])`
Real-Life: `knex migrate:latest`
Programatically: `knex.migrate.latest()`

#### Working with Seed files

1. `knex seed:make seed_name`
2. `knex seed:run`

**Seed File**

```js
exports.seed = (knex, Promise) => {
  return Promise.all([
    knex('users').del(),
    knex('users').insert([
      {firstName: 'Alice'},
      {firstName: 'Bob'}
    ])
  ]);
};
```

Cool idea: Fake data

```js
var faker = require('faker');

let createRecord = (knex, id) => {
  return knex('users').insert({
    id,
    username: faker.internet.userName(),
    email: faker.internet.exampleEmail(),
    created_at: new Date(),
    updated_at: new Date()
  })
}
```

DB Converter:
- https://dbconvert.com/sqlite/mysql/ -> C:\Program Files (x86)\DBConvert\SQLite2MySQLPro\

## Advanced Knex

### Migration

```js
exports.up = (knex, Promise) => {
  return Promise.all([
    knex.schema.createTable('categories', (table) => {
      table.increments('ID').primary().unsigned();
      table.string('COLOR').notNullable();
      table.timestamp('CREATED').notNullable().defaultTo(knex.fn.now());
      table.timestamp('LASTMODIFIED').notNullable().defaultTo(knex.fn.now());
      table.string('NAME').notNullable();
      table.string('SLUG').notNullable();
    })
  ]);
};

exports.down = (knex, Promise) => {
  return Promise.all([
    knex.schema.dropTableIfExists('categories')
  ]);
};
```

```js
exports.up = (knex, Promise) => {
  return Promise.all([
    knex.schema.createTableIfNotExists('categories', (table) => {
      table.increments();
      table.string('color').notNullable();
      table.string('name').notNullable();
      table.string('slug').notNullable();
      table.timestamps();
    })
  ]);
};

exports.down = (knex, Promise) => {
  return Promise.all([
    knex.schema.dropTableIfExists('categories')
  ]);
};
```

### BaseModel (requires Objection.js)

```js
const knexfile = require('../../knexfile');
const knex = require('knex')(knexfile.development);
const Model = require('objection').Model;

class BaseModel extends Model {
  $beforeInsert() {
    const date = knex.fn.now();
    this.CREATED = date;
    this.LASTMODIFIED = date;
  }

  $beforeUpdate() {
    this.LASTMODIFIED = knex.fn.now();
  }
}

module.exports = BaseModel;
```

### m:n relationships 

- http://www.dancorman.com/knex-your-sql-best-friend/
- https://travishorn.com/what-did-i-learn-this-week-knex-js-bookshelf-js-95d3490e3a6f

## Postgres
- https://devcenter.heroku.com/articles/heroku-postgresql#connecting-in-node-js
- Add Postgres: https://dashboard.heroku.com/apps/vast-tundra-27793/resources
- Backups: https://devcenter.heroku.com/articles/heroku-postgres-import-export

## Check Backups
- Capture binary backup from Heroku dashboard: https://data.heroku.com/datastores/fa553677-1191-42c7-8adf-d052ac6060a3#durability
- Use the following command to turn binary into plain text: `pg_restore backup.bin > backup.sql`

## Security
- http://expressjs.com/en/advanced/best-practice-security.html
- Security, Scaling, Caching: Advanced Express Web Application Development

## Debugging

- [View logs](https://devcenter.heroku.com/articles/logging#view-logs)

**Get real-time log stream**

```bash
heroku logs --source app --tail --app=welovecoding
```

**Get latest log**

```bash
heroku logs --tail --app=welovecoding
```

**Get log files via bash**

```bash
heroku run bash --app=welovecoding
less ./.npm/_logs/2017-07-11T08_26_18_056Z-debug.log
```

## Environment variables

**List all environment variables**

```bash
heroku run printenv --app welovecoding
```

**Copy Heroku config var to your local .env file**

```bash
heroku config:get CONFIG-VAR-NAME -s  >> .env
```

## Scaling
- [Web Dyno Autoscaling](https://devcenter.heroku.com/articles/scaling#autoscaling)

## Authentication

### JSON Web Tokens
- https://jonathanmh.com/express-passport-json-web-token-jwt-authentication-beginners/
- https://scotch.io/tutorials/authenticate-a-node-js-api-with-json-web-tokens

## Express.js

### Middleware
- https://www.safaribooksonline.com/blog/2014/03/10/express-js-middleware-demystified/

## Node.js at Scale
- https://blog.risingstack.com/monitoring-nodejs-applications-nodejs-at-scale/

# hapi.js

- hapi.js vs express: https://stackoverflow.com/a/30532321/451634

## Getting started
- https://futurestud.io/tutorials/hapi-get-your-server-up-and-running
- https://hapijs.com/tutorials/getting-started
- https://github.com/dwyl/learn-hapi
- https://github.com/hapijs/university
- https://manning-content.s3.amazonaws.com/download/8/1349889-f006-40f2-88a7-5567480fb4f7/SampleChapter02.pdf
- https://www.thepolyglotdeveloper.com/2017/10/building-restful-api-nodejs-hapi-framework/

# Objection.js
- Subclasses inherit the connection

# knex.js

## Different ways to do something:

```javascript
table.increments('id').primary().unsigned();
```

->

```javascript
table.increments().primary();
```

---

```javascript
knex.schema.alterTable('categories', (table) => table.timestamps(false, true))
```

->

```javascript
knex.schema.alterTable('categories', (table) => table.timestamp('created_at').notNullable().defaultTo(knex.fn.now()))
```

->

```javascript
alter table "categories" add column "created_at" datetime not null default CURRENT_TIMESTAMP
```

## Cheat Sheets
- https://devhints.io/knex

# React

## Router
- https://www.youtube.com/watch?time_continue=1&v=a4kqMQorcnE

## PropTypes
- https://stackoverflow.com/a/41499419/451634

## BrowserHistory
- https://stackoverflow.com/a/30938949/451634

## Redux
- https://github.com/notrab/create-react-app-redux

## Lifecycle
- https://engineering.musefind.com/react-lifecycle-methods-how-and-when-to-use-them-2111a1b692b1

## Universal / Isomorph App
- https://ebaytech.berlin/universal-web-apps-with-react-router-4-15002bb30ccb

# hapi v17
- https://github.com/hapijs/hapi/issues/3658
- https://github.com/hapijs/hapi/blob/v17.0.0/API.md
- https://hapijs.com/updates
- https://github.com/fs-opensource/futureflix-starter-kit/pull/1/files
- https://futurestud.io/tutorials/hapi-v17-upgrade-guide-your-move-to-async-await

## Jest Setup

```bash
yarn add --dev babel-jest jest raf react-test-renderer redux-mock-store
```

## Characteristics of Heroku

Machines (dynos) restart after 1 day and lose data on restart.

Sources:
- "The Heroku filesystem is ephemeral - that means that any changes to the filesystem whilst the dyno is running only last until that dyno is shut down or restarted. Each dyno boots with a clean copy of the filesystem from the most recent deploy.", https://help.heroku.com/K1PPS2WM/why-are-my-file-uploads-missing-deleted
- "Dynos running on Heroku are cycled at least once per day", https://devcenter.heroku.com/changelog-items/354
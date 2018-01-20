To use ModelFactory, first you need to install it via npm

    > npm i -S cosmodog-model-factory

Then you need a JSON-Schema to configure your model. We'll use the [Person example](http://json-schema.org/examples.html) from JSON-Schema's website
For the sake of this walk-through, let's save that schema locally to a file called `person.schema.json`
That's all we need to start creating models

To create our first model, let's go into the NodeJS REPL, and get references to `modelFactory()` and our Person schema

    node-repl> modelFactory = require('cosmodog-model-factory')

Now let's use the Person schema we saved, and use the factory to create our own Person model class

    node-repl> Person = modelFactory({ schema: require('./person.schema.json') })

We now have a Person class, which we can use to create Person objects

    node-repl> person = new Person()
    node-repl> Error: should have required property 'firstName'
    node-repl>     at new Model (/Users/robertcurl/cosmodog/mf-sandbox/node_modules/cosmodog-model-factory/build/model-factory.js:77:40)

What? 
ModelFactory works by taking the constraints defined in your schema and then bakes them into the property definitions using [`Object.defineProperty`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty)
Since our Person schema requires `firstName` and `lastName`, when we try to create a new Person, it fails validation.
So let's try again, but with all the required fields

    node-repl> person = new Person({firstName: 'Rob', lastName: 'Curl'})
    node-repl> Model {
    node-repl>   firstName: [Getter/Setter],
    node-repl>   lastName: [Getter/Setter],
    node-repl>   age: [Getter/Setter],
    node-repl>   [Symbol(DATA)]: Model { firstName: 'Rob', lastName: 'Curl' } }

PERFECT!
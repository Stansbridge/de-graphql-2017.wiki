## Typed representation
To build a schema you need to define nodes and their connections or relationships. Defining nodes in GraphQL is done by building typed definitions.

```graphql
type Person {
  name: String
  meetups: [Meetup]
}

type Meetup {
  name: String
  members: [Person]
}
```

## Forget N+1... give me ALL the data
If you were querying a standard REST API to retrieve all members in a meetup it might look something like this...

```http
GET /meetups/:id
```

```http
GET /person/1
GET /person/2
...
GET /person/n
```

If you were querying a GraphQL API it would look something like this...

```graphql
query {
  meetups {
    members {
      name
    }
  }
}
```

To do this in a single round trip offers a significant performance increase for your client. This is important as more of our development is shifting to mobile.

This example is boring. We can do better... in one round trip...

```graphql
query {
  meetups {
    members {
      name
      meetups {
       name
       members {
         name
       }
      }
    }
  }
}
```

## Efficiency
When you work against a REST API you get all the data for each node on every request. There are some problems with this:

What if, you only need a few attributes in the returned payload?
What if, (as a developer of an API consumed by others) you want to know which attributes no one is using?

With GraphQL these are no longer problems to deal with. You ask and get exactly what you need and because of this you can easily analyze incoming requests to determine which attributes are not of use.

## Refactoring/Deprecation
The GraphQL specification defines directives that are described in the schema as a method of deprecating attributes and nodes.

```graphql
type Person {
  name: String @deprecated(reason: "We will be splitting name into firstName and lastName fields.")
  firstName: String
  lastName: String
  meetups: [Meetup]
}
```

## Parameters
Sometimes you will want to retrieve data with some criteria... those parameters are typed too...

```graphql
input DateRangeInput {
  from: String!
  to: String!
}

type Meetup {
  name: String!
  members: [Person]!
  events(range: DateRangeInput): [Event]!
}
```

We have defined a new type, an input type `DateRangeInput` which requires `from` and `to` strings which cannot be null (`String!`). We have exposed a new field on our `Meetup` type which accepts an optional (missing `!`) range parameter. This field returns a list of `Event` type.

It's worth noting you can't mix input and output types in GraphQL. They have to be defined separately. You can use your programming language of choice to reduce duplication if an input type for a node has a similar output to the output type.

You can see we've also changed our output types to declare that the response will always be a string with `name` and arrays with `members` / `events` fields... otherwise it is perfectly acceptable to return a null value for those fields.

A query for this would look similar to:
```graphql
query {
  meetup(id: 1) {
    events(range: { from: "2017-11-18", to: "2017-12-05" }) {
      date
      title
      description
    }
  }
}
```

## Productive Programming
Schema provides all the utility a developer needs to consume the API, it is self documenting and can be parsed by tools to improve the experience of working with the technology. There is a utility available called "GraphiQL", this consumes any GraphQL schema and will expose a lovely web based UI to experiment with.
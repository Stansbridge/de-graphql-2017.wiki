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



## Efficiency/Performance
Perspective from mobile developer. 

## Refactoring/Deprecation
API deprecation and other annotations. Endpoint documentation self describing: GraphiQL.

## Productive Programming
Schema provides all the utility a developer needs to consume the API. Requests don't need to be chained, if you build a REST API you make the decision: Simple or Useful?

## Transport Agnostic
raw socket, http

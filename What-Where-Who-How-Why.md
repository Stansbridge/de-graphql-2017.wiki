## What

Query language for your API
> It is not a database.

It looks like this... 
```graphql
query {
  example {
     foo
  }
}
```

Reminds us of this...
```sql
SELECT `example`.`foo`...
```

## Who
Written by Facebook, used internally and released to the open source community
Adoptions: Github..., ..., 

> (Similar to Go) Developed by Facebook, open specification and open to contribution

## Where

Sits in your stack here... 
UI | GraphQL | Business Logic

and replaces or sits alongside your existing technology...
UI | REST API / GRAPHQL | Business Logic

and if you need a hand deprecating... it can always sit in front of your existing technology
UI | GRAPHQL | REST API | Business Logic

## How
GraphQL: Javascript, PHP, Go, Java etc...
Consumers: Relay, Apollo

Expose a schema...
... As GraphQL (or as JSON)
```graphql
schema {
  query: Query
}
type Query {
  example: Example
}
type Example {
  foo: String
}
```

Query the schema...
```graphql
query {
  example {
     foo
  }
}
```

## Why
Types, N+1, Refactoring/Deprecation, Performance/Efficiency, Productivity, Transport, new/shiny.
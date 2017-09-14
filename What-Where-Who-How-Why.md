## What

Query language for your API
> It is not a database.

You build a graph of your business domain by creating a schema, your schema is built by defining nodes and how they connect or relate to each other.

A GraphQL query looks like this... 
```graphql
query {
  example {
     foo
  }
}
```

>Reminds us of this...
>```sql
>SELECT `example`.`foo`...
>```

## Who
Written by Facebook, used internally and released to the open source community
Adoptions: Github..., ..., 

> (Similar to Go) Developed by Facebook, open specification and open to contribution

## Where

Sits in your stack here... 
UI | GraphQL | Business Logic

and replaces or sits alongside your existing technology...

>UI | REST API / GRAPHQL / RPC | Business Logic | Persistance

>UI | GRAPHQL | REST API / RPC | Business Logic | Persistance

It is transport agnostic... you can query a graphql however you please... socket, http, whatever.

## How
GraphQL: Javascript, PHP, Go, Java etc...
Consumers: Relay, Apollo

Expose a schema...
... As GraphQL 
>(or as JSON)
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
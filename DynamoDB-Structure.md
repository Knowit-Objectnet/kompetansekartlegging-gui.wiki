Fill inn about how to create and modify table structures


# Dynamodb Intro

Dynamodb is a key-value database.
We use it with aws and AppSync, and GraphQL as query language.




# Dynamodb Types

For documentation from Amplify itself, look [here](https://docs.amplify.aws/cli/graphql-transformer/directives).

`@model` is used to define a table. Without it you will just create a object that can be placed as an item.

`@key` is used to define primary key. Also lets you define two keys to make a sorting key to sort the database before queries.

`@auth` defines roles allowed to access a table, and with what permissions.

`@connection` defines a connection between tables. Used to connect a field with a key from another table.

`@function` defines a connection to a lambda function to run whenever this field is part of a mutation.

(there are more, but we are currently not using any)


# Dynamodb Queries

Mutations - modification of items in a table (create, update, delete)
Query - getting items from a table (get, list)









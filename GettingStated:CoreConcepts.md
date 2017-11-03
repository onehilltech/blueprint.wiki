![Blueprint Core Concepts](assets/images/blueprint-core-concepts.png)

A Blueprint application is composed of the following main components:

## Router

The router represents the public facing interface for your application. The router
defines paths, which are exposed as URLs to the client. The paths are then mapped
to actions on a controller.

## Controller

The controller represents the application-logic executed for a given request. The
controller has actions that are bound with paths. The controller has no knowledge
of what path is a bound to, and it does not need this knowledge.

## Models

The models represent the data managed by the application. The data could be an 
in memory data model, or a database. It depends on the application, and its needs.

## Views

The views represent the visual representation of the data returned by 
the application. A view could be a HTML page, or a JSON document.

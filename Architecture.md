# Architecture

@todo: php application which might use some of the features of php 7, build on top of the nette framework

@todo: discussed only important parts of the system or the interesting ones

## Nette Overview

@todo: nette in general

### Handling of Exceptions

@todo: exception handling

### Routing

Basic routing in Nette is quite simple and straightforward, but if there is complexity needed, it can be polished into very complex structure. Routing in CUK is fortunatelly simple and uses automatic detection of presenters and actions. This is managed through `App\RouterFactory` factory class in *create()* method. 

## Users Management

@todo: users management

## Configuration

@todo: config

## Database Layer

There is no reason to use plain SQL thus database abstraction was engaged, specifically well-known [**Doctrine 2 ORM**](http://www.doctrine-project.org/) framework.

@todo: database

@todo: fixtures

## Remote Loading

@todo: guzzlehttp and how datas are loaded from ifmsa.org

## Tables and PDFs Generation

@todo: libraries

## Payment Gateway

More about payment gateway, its implementation and integration within external service, can be found in separate article [[Payment Gateway]].

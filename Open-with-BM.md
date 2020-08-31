**NotYetImplemented()** *this page is about a feature that isn't yet implemented in BM. everything in this page may be subject to changes.*

## Usage
this feature may be used to create _badges_ or _links_ that can start BM and send some data to it (ex. send a package id to view).

## implementation
the implementation is splitted in three parts:
1) register urlhandler.exe as url handler for the `bm://` protocol
2) an external application that receives the URL for the view to open and starts BM.
3) a socket server inside BM (on port 20306) that receive the url from the external application and make BM react to it.

## API

#### open package view
`bm://openview/package/{id}`

#### open mod view
`bm://openview/mod/{id}`

#### open plugin view
`bm://openview/plugin/{id}`


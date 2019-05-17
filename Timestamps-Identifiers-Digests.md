This describes the functional overview of the software. This document is a mix of the current state and the desired state of the software.

## Timestamps

Each object has a `created` and `modified` date. `created` is set once when the object is created. `modified` is updated when the object is changed.

## Identifiers

Each object has a universally unique identifier (UUID) that is assigned when the object is created.

## Digests

Digests may be used to identify a snapshot of the object at a given time. Digests must be stored outside the object they represent, but the digest should normally include the identifiers and timestamps as part of the data to be digested.

Digests may be used for authenticating data.

## Handling Objects with Matching Identifiers

TBD

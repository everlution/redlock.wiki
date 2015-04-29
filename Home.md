## Distributed locks with Redis

This library is an implementation of the [Redlock] [1] algorithm.

It is worth it to take a look at the wikipedia page for [distributed locking] [2].

## Requirements

* PHP >= 5.4
* Redis

## Adapters

An adapter is a class that maps a specific Redis master instance which is supposed to store the lock.

The current available adapters are:

* [Predis] [3] - `\Everlution\Redlock\Adapter\PredisAdapter`

Every adapter must implement the interface `\Everlution\Redlock\Adapter\AdapterInterface`. 

Theoretically it is possible to mix different adapters  even using different technologies. For example we can have a cluster of 5 adapters with 3 of them using Redis (of which 2 are using the Predis adapter and 1 the PHP Redis extension adapter) and 2 of them using MySQL, however this is not a good idea. 

## Locks

The library allows to acquire different types of locks.

### Null (NL)

Indicates interest in the resource, but does not prevent other processes from locking it. It has the advantage that the resource and its lock value block are preserved, even when no processes are locking it.

### Protected Read (PR)

This is the traditional share lock, which indicates a desire to read the resource but prevents other from updating it. Others can however also read the resource.

### Protected Write (PW)

This is the traditional update lock, which indicates a desire to read and update the resource and prevents others from updating it. Others with Concurrent Read access can however read the resource.

### Concurrent Read (CR)

Indicates a desire to read (but not update) the resource. It allows other processes to read or update the resource, but prevents others from having exclusive access to it. This is usually employed on high-level resources, in order that more restrictive locks can be obtained on subordinate resources.

### Concurrent Write (CW)

Indicates a desire to read and update the resource. It also allows other processes to read or update the resource, but prevents others from having exclusive access to it. This is also usually employed on high-level resources, in order that more restrictive locks can be obtained on subordinate resources.

### Exclusive (EX)

This is the traditional exclusive lock which allows read and update access to the resource, and prevents others from having any access to it.

## Locks truth table

| Mode  | NL | CR | CW | PR | PW | EX |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| **NL** | Y  | Y  | Y  | Y  | Y  | Y  |
| **CR** | Y  | Y  | Y  | Y  | Y  | N  |
| **CW** | Y  | Y  | Y  | N  | N  | N  |
| **PR** | Y  | Y  | N  | Y  | N  | N  |
| **PW** | Y  | Y  | N  | N  | N  | N  |
| **EX** | Y  | N  | N  | N  | N  | N  |

## To do

* Add a new adapter for [PHP Redis extension] [4]

## Contributors

* [Michael Caldera] [5]

[1]: http://redis.io/topics/distlock
[2]: http://en.wikipedia.org/wiki/Distributed_lock_manager
[3]: https://github.com/nrk/predis
[4]: https://github.com/phpredis/phpredis
[5]: https://github.com/michcald
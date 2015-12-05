## RedisIdKey

``` [RedisIdKey] ```

## RedisSetOrderKey

``` [RedisSetOrderKey] ```

Used on Objects that are going to stored in Redis Sorted Sets (ISet<object>). Can be used on Properties that are int, long, double, DateTime. Used in conjunction with RedisSortedSet<object>() it will automatically determine the score of the inserted item. 

## RedisPrefix

This Attribute should be avoided unless you really need to rename classes to avoid conflicts or renamed classes. This Attribute is to be placed on any class, or collection property. Normally classes and lists are named within a redis database by thier class names.

## RedisSuffix

This Attribute should be avoided unless you really need to rename classes to avoid conflicts or renamed classes. This Attribute is to be placed on any class, or collection property. Normally classes and lists are named within a redis database by thier class names.

## RedisDeleteCascade

``` [RedisDeleteCascade(Cascade = boolean)] ```

Sets whether or not the underlying objects are deleted when removed from a List, Set, Dictionary. This is useful for when an Item will be stored within 2 or more collections.
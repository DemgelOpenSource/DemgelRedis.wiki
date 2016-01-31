## DemgelRedis ObjectManager

ObjectManager is easier to use than it may seem, it is very similar to a ORM, it uses POCOs with attributes and a few Decorator Interfaces to make things work.

The first thing you need to know is the Interface 'IRedisObject' almost everything you save (in regards to some Interfaces) will be IRedisObjects and are required to have this Interface.

```c#
public class SomePoco : IRedisObject
{
    [RedisIdKey]
    public virtual string Id { get; set; }

    public virtual string AString { get; set; }
}
```

That class is now ready to be considered for saving.

```c#
RedisObjectManager manager = new RedisObjectManager() // This creates the manager object

public void AMethod()
{
    // Will create a proxy with ID 123
    manager.RetrieveObjectProxy<SomePoco>("123", connection.GetDatabase());

    // Will create a proxy with a generated ID
    manager.RetrieveObjectProxy<SomePoco>(connection.GetDatabase());
}
```

That example assumes have already have a ConectionMultiplexer available.

In this case the Id is a string. Currently the initial object Id needs to be a string.

It represents the ID of this object and will be used to get this object from Redis. You can get this value from anywhere, such as after a user logs in and you get his unique user id from a database.

Now we are still missing one very important thing... Where does the ID get stored? That Attribute
'RedisIdKey', put this on a Property to signify that it is the Key.

```c#
    [RedisIdKey]
    public virtual string Id { get; set; }
```

Ok, once the object is loaded, the ID will be populated with the Object Id, so you can get it later if you like. Now, you will notice the virtual property there, SomeValue, it needs to be virtual, that is how the system knows what values are saved. When you set SomeValue it is automatically saved to the RedisDatabase (and Backing database, but that is for another time)

One of the nice things, is that these values are ***Automatically Saved***, there is no need to call any SaveChanges() or SaveObject()... it is just done.

### Lists
You can add lists to the POCO as well

```c#
public class SomePoco : IRedisObject
{
    ...

    public virtual IList<RedisValue> SomeList { get; set; } = new IList<RedisValue>();
}
```

This will create a list. The underlying List can be of any that implements IList. Currently Add, Set, and Remove methods are supported out of the box. The value of the list can be most base objects (ie, string, int, long) and other IRedisObjects (objects that implement IRedisObject).

If you use IRedisObjects in a list, ids will be generated for you and a relational system is used to recall these items (the keys are held in the list on Redis, and the Objects are separate objects). Items in a RedisObject list can be shared with different lists in different objects. So for example, you could have a list of subscriptions that a member belongs to in their own lists, without duplicated the base object.

Adding an Item to a IRedisObject list is very simple.

```c#
AList.Add(new SomePoco()); // this would do it

var value = new SomePoco { Name = "Fred" };
AList.Add(value); // This also works

// In objects that are somewhat more complicated (ones that contain additional Lists/Dictionary/Sets
// You will need to create the proxy first, or add it to the main object before adding items to the collections
AList.Add(value);
value.BList.Add(anotherValue);
// OR
var value = manager.RetrieveObjectProxy(database.GetConnection());
value.AList.Add(anotherValue);

```

The Proxies for these objects are created quietly in the background for you, and their values are ***Automatically Saved*** for you.

Now, if you wanted to say, add a subscription reference to a members list

```c#
var subscription = SubList[3]; // we are assume this list was already gathered from redis earlier
MemberSubList.Add(subscription); // Its added, the base object in redis will not be modified but the reference is added to the list.
```

### Dictionary
Not supported yet, but will be very similar to Lists

### Sets (Currently Sorted Sets)
Sets are lists of unique objects. You can add/remove any item and it will be updated Automatically in the database (and Backing Database)

``` example in the future ```

Caveat: Currently ISet<T> is considered a shorted set, I will make this change in the near future to use ISortedSet<T> and you will need to use RedisSortedSet<T> as the object type. This will likely also change in the near future.
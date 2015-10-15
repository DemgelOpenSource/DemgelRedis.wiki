## DemgelRedis ObjectManager

ObjectManager is easier to use than it may seem, it is very similar to a ORM, it uses POCOs with attributes and a few Decorator Interfaces to make things work.

The first thing you need to know is the Interface 'IRedisObject' almost everything you save (in regards to some Interfaces) will be IRedisObjects and are required to have this Interface.

```c#
public class SomePoco : IRedisObject
{}
```

That class is now ready to be considered for saving.

The next thing to consider is the prefix and suffix, these are going to help in create the unique key that is required for all RedisObjects (and even ILists) to be saved with conflict.

These come in the form of Attribute `RedisPrefix` and `RedisSuffix` and they can be used on class or property levels, although are ignored on any property that is not an interface, I will explain why later.

```c#
[RedisPrefix(Key = "someprefix")]
[RedisSuffix(Key = "somesuffix")]
public class SomePoco : IRedisObject
{
}
```

Now we are getting somewhere, this will be saved to the redis database with a key similar to 'someprefix:123:somesuffix'. Well, now I bet you are asking where the 123 comes from. Well, actually it comes from many places, but you are required to set it on at least the first instance of the object when you save it, but even then not directly.

```c#
RedisObjectManager manager = new RedisObjectManager() // This creates the manager object

public void AMethod()
{
    manager.RetrieveObjectProxy<SomePoco>("123", connection.GetDatabase());
}
```

That example assumes have already have a ConectionMultiplexer available, but lets explain this.
The ID is a string, it has to be a string. Unfortunately that is a limitation for convenience this case. It
represents the ID of this object and will be used to get this object from Redis. You can get this value from anywhere, such as after a user logs in and you get his unique user id from a database.

Now we are still missing one very important thing... Where does the ID get stored? Thats another Attribute
'RedisIdKey', put this on a Property to signify that it is the Key.

```c#
public class SomePoco : IRedisObject
{
    [RedisIdKey]
    public string Id { get; set; } // Notice how this value is NOT virtual, it cannot be virtual

    public virtual string SomeValue { get; set; }
}
```

Ok, once the object is loaded, the ID will be populated with the Object Id, so you can get it later if you like. Now, you will notice the virtual property there, SomeValue, it needs to be virtual, that is how the system knows what values are saved. When you set SomeValue it is automatically saved to the RedisDatabase (and Backing database, but that is for another time)

One of the nice things, is that these values are ***Automatically Saved***, there is no need to call any SaveChanges() or SaveObject()... it is just done.

### Lists
You can add lists to the POCO as well

```c#
public class SomePoco : IRedisObject
{
    ...
    [RedisPrefix(Key = "listPrefix")]
    public virtual IList<RedisValue> SomeList { get; set; } = new IList<RedisValue>();
}
```

This will create a list, how nice, currently for single values, a RedisValue is all that is supported, they are very versatile, and can hold many different base values. Also, a RedisPrefix and or RedisSuffix should be used to name the list in Redis, the Id from the main object will be use to correlate the list to this object. I am currently working on using different value base value types. One of the main advantages to lists are (and I know I just said you can only use RedisValue) I lied... You can also use other IRedisObjects. They still should have RedisPrefix and or Suffixes.

If you use IRedisObjects in a list, ids will be generated for you and a relational system is used to recall these items (the keys are held in the list on Redis, and the Objects are separate objects). Items in a RedisObject list can be shared with different lists in different objects. So for example, you could have a list of subscriptions that a member belongs to in their own lists, without duplicated the base object.

Adding an Item to a IRedisObject list is very simple.

```c#
AList.Add(new SomePoco()); // this would do it

var value = new SomePoco { Name = "Fred" };
AList.Add(value); // This also works
```

The Proxies for these objects are created quietly in the background for you, and their values are ***Automatically Saved*** for you.

Now, if you wanted to say, add a subscription reference to a members list

```c#
var subscription = SubList[3]; // we are assume this list was already gathered from redis earlier
MemeberSubList.Add(subscription); // Its added, the base object in redis will not be modified but the reference is added to the list.
```

### Dictionary
Not supported yet, but will be very similar to Lists
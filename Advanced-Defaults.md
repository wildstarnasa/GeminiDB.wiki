We talked about smart defaults before, what we talked about in the previous section certainly is useful, but not particularly smart.

There are two "magic" keys you can use in the default table. The first is ```['*']```, let us look at an example defaults table, and see how it works.

```lua
local defaults = {
  profile = {
    modules = {
      ['*'] = {
        enabled = true,
        visible = true,
      },
      moduleB = {
        enabled = false,
        visible = true,
      },
    }
  }
}
```

The ```['*']``` key defines a default table for any key that was not explicitly defined in the defaults. 
For example, using the above defaults i could access ```self.db.profile.modules.moduleA.enabled``` and i would get ```true```. Because moduleA was not explicitly defined in the defaults table, it'll use the defaults provided by the ```['*']``` key.
Any key that was explicitly defined in the options table will *not* inherit any of the values defined in the ```['*']``` key.

The second magic key is ```['**']```. It works similar to the ```['*']``` key, except that it'll also be inherited by all the keys in the same table. Using the above example:

```lua
local defaults = {
  profile = {
    modules = {
      ['**'] = {
        enabled = true,
        visible = true,
      },
      moduleB = {
        enabled = false,
        --visible = true,
      },
    }
  }
}
```

As you see, the ```visible``` attribute in the moduleB table has been commented.
However, you can still access ```self.db.profile.modules.moduleB.visible``` and it will still be true, because it was defined to default to true in the ```['**']``` key.

The difference between ```['*']``` and ```['**']``` is small, but defining. In many cases you will want inheritance the inheritance provided by the later, but there are cases where you'll only want ```['*']```.

Of course the default value provided by ```['*']``` can also be a plain value, and not only a table. The common use would be a section where you store the state of your modules. The whole table would have a ```['*'] = false``` key, and every module that is enabled a explicit ```true``` key (or vice versa).
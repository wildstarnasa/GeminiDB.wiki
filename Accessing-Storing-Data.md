Of course we want to store and access data in our new DB. 
We'll have to choose a data-type first, we'll use *profile* for now, and discuss the other options later.
The *profile* data type allows the user to choose which profile is active for every character. Its the most commonly used data-type in GeminiDB-1.0.

Lets say we want to check if optionA is enabled, and if it is, store the players name in the DB. We're extending our previous snippet with a ```OnEnable``` function to do this.

```lua
function GeminiDBExample:OnEnable()
  if self.db.profile.optionA then
    self.db.profile.playerName = GameLib.GetPlayerUnit:GetName()
  end
end
```

You can see in this example how we used the *profile* data-type, and accessed the profile DB. Using this method, you can save any data in the DB - strings, numbers, complete tables.

If you want to organize the content of your DB a bit more, you can of course create tables in it, and store the data in there. You can access any content of the DB like any other table.
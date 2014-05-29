Now that we have the basics done, we can look at setting some default values for the DB.
Defaults are defined as a table, and follow the same layout as you would want your DB to look like in the end.

Lets start off with a small example:

```lua
GeminiDBExample = Apollo.GetPackage("Gemini:Addon-1.1").tPackage:NewAddon("GeminiDBExample")

local defaults = {
  profile = {
    optionA = true,
    optionB = false,
    suboptions = {
      subOptionA = false,
      subOptionB = true,
    },
  }
}

function GeminiDBExample:OnInitialize()
  self.db = Apollo.GetPackage("Gemini:DB-1.0").tPackage:New(self, defaults)
end
```

As you can see, we defined the *defaults* table pretty similar to how our DB should look like. You'll see the *profile* data-type there again, as we can use one defaults table for all data-types at once, you'll have to specify the data-type in the defaults table.
Additionally, we supplied the defaults table as the second argument to the GeminiDB-1.0 call.
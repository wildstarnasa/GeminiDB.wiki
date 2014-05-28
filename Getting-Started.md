You can use GeminiDB either with GeminiAddon or in a stand-alone configuration.

Simply assigned the result of the New call to where you want to store the database.

**Note:** Using GeminiDB automatically assigns `OnSave` and `OnRestore` handlers to your Addon and overwriting them will most likely cause the DB to not load properly.

```lua
GeminiDBExample = Apollo.GetPackage("Gemini:Addon-1.0").tPackage:NewAddon("GeminiDBExample")

function GeminiDBExample:OnInitialize()
  self.db = Apollo.GetPackage("Gemini:DB-1.0").tPackage:New(self)
end
```
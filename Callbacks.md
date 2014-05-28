GeminiDB offers a set of callbacks through CallbackHandler-1.0 which notify you of all important changes to the database.

All callbacks have the database as their first argument, and most callbacks provide additional information in their arguments.

The following Callbacks are currently implemented:

**OnNewProfile(db, profile)**
* Fires when a new profile is created, usually used to apply custom defaults that cannot be handled through GeminiDB.

**OnProfileChanged(db, newProfile)**
* Fires after changing the profile.

**OnProfileDeleted(db, profile)**
* Fires after a profile has been deleted.

**OnProfileCopied(db, sourceProfile)**
* Fires after a profile has been copied into the current active profile.

**OnProfileReset(db)**
* Fires after the current profile has been reset.

**OnDatabaseReset(db)**
* Fires after the whole database has been reset. (Note: OnProfileReset will fire as well)

**OnProfileShutdown(db)**
* Fires before changing the profile.

**OnDatabaseShutdown(db)**
* Fires when logging out, just before the database is about to be cleaned of all GeminiDB metadata.

**OnDatabaseStartup(db)**
* Fires when the database restore occurs.  Will not fire if no database has been saved previously.

When using the profile data type, a common use of the callbacks would be:

```lua
function MyAddon:OnInitialize()
  self.db = Apollo.GetPackage("Gemini:DB-1.0").tPackage:New(self, defaults)
  self.db.RegisterCallback(self, "OnProfileChanged", "RefreshConfig")
  self.db.RegisterCallback(self, "OnProfileCopied", "RefreshConfig")
  self.db.RegisterCallback(self, "OnProfileReset", "RefreshConfig")
end

function MyAddon:RefreshConfig()
  -- would do some stuff here
end
```

The three callbacks in the snippet above all basically mean the same: The active profile changed.
The user changed it to another profile, another profile was copied into the active profile, or it was reset to the default values. 
Either way, we need to refresh our settings.

Every addon that uses profiles should use those 3 callbacks to be notified about any change in the active profile, for a consistent and smooth transition between profiles.
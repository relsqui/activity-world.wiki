Places have
* name (attribute)
* Profile describing them
  * description (summary attribute)
  * Collection of exits (Places directly? or would an intermediate object be helpful?)
  * Collection of Persons in them
  * Tags with access settings (who can link here? who can update it? who can change these settings?)
* Tombstone, when they get deleted? (to redirect links)

Persons have
* name (attribute)
* inbox/outbox
* Profile describing them
  * description (summary attribute)
* Tags with current and home locations (or do these go in profile? or somewhere else?)

Persons can
* Travel to Places that are either exits from their current Place, or their home
* see profile information for their current Place and other Persons in it
* talk and emote to people in their current Place (Create Note? how to differentiate emotes?)
* edit their own name and description (Update Person/Profile)
* Create Places and Update Places/Profiles, given appropriate permissions (including changing exits and ACLs)
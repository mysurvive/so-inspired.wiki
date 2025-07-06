- Description: Change the messages that appear in chat when certain inspiration-related criteria are met.
- Type: Global
- Default:
  - Add Inspiration Message: `$$NAME$$ has gained $$INSPIRATION_NAME$$!`
  - Maximum Inspiration Message: `$$NAME$$ was granted $$INSPIRATION_NAME$$, but can't have any more. Don't forget to use your $$INSPIRATION_NAME$$!`
  - Remove Inspiration Message: `$$NAME$$ has used $$INSPIRATION_NAME$$!`
  - No Inspiration Message: `$$NAME$$ attempted to use $$INSPIRATION_NAME$$, but doesn't have any!`
- Explanation: The module parses and replaces specific strings in order to customize messages that are sent to chat when certain criteria are met.
  - Add Inspiration Message: Sent when inspiration is added
  - Maximum Inspiration Message: Sent when inspiration would be added, but the player is already at their maximum
  - Remove Inspiration Message: Sent when inspiration is removed
  - No Inspiration Message: Sent when inspiration would be used, but the player has no more inspiration

The two variables that are available at the time of this writing are:
 - `$$NAME$$`: translates to the name of the player that is meeting the criteria
 - `$$INSPIRATION_NAME$$`: translates to the setting for "Inspiration Name"

Any sentence is allowed, as long as the two reserved variables are used as intended.
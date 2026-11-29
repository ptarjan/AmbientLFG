# Group Finder findings (design notes)

What the 12.x Group Finder API does and does not give an addon, and what that means for
AmbientLFG's filtering. Each claim was checked against the live client or the Blizzard UI source.

## A listing's key level is not matchable

The title of a listing is a kstring (`|Ks1969|k0000...|k` token) even when the group typed it
themselves. A dump of live M+ listings reads `name=kstring` with `cmt=text`: comments are plain
text and readable, titles are not. Text inside a kstring can only be printed, never matched.

**Printing is the trap, not the test.** The chat frame renders a kstring, so a dump of `info.name`
shows `"+14"` on screen while Lua holds an opaque token no `find` will ever hit. Print the MATCH
RESULT, never the string: `/alfg diag` prints `missed: 14` per listing, which is the matcher
reporting it cannot see what the screen shows. A field-kind test (`v:find("^|K")`) beside the
rendered value makes the two disagree visibly.

So a key-level rule word cannot work. Routes that remain:

- The Group Finder's search box is a key-RANGE filter (`6-10` syntax) evaluated engine-side against
  the true level, read back through `C_LFGList.GetFilteredSearchResults()`. The filter is persistent
  engine state tied to the secure search box, so it outlives the window being closed. With
  `box="14-14"` every listing returned is a +14, against an unranged dump mixing +13, +14 and +15.
  It is the only thing that can select a key level, which is why the addon replays the user's
  search instead of storing filter text of its own.
- The comment field, which is plain text.

Comparing `GetSearchResults()` against `GetFilteredSearchResults()` does not test the box: the box
is part of the search request, so the server has already applied it to both lists and equal counts
are normal. The pair only reports whether the client dropped anything further.

Fuzzy matching: stretching every character makes "+18" match "+188" and "+2" match every key from
+20 to +29, so digits need a `%f[%d]` / `%f[%D]` frontier at each end.

## The server cannot be asked to text-match

The search box is a secure EditBox (`secureReferenceKey="LFGListSearchBox"`,
`securityDisableSetText="true"`, `LFGList.xml`); its text is consumed engine-side. Blizzard's own
`LFGList.lua` calls `C_LFGList.Search(categoryID, filters, preferredFilters, languages, nil,
advancedFilters)` with no text argument, and `LFGListSearchPanel_DoSearch` reads `SearchBox:GetText()`
only to detect a change. `C_LFGList.Search` takes `categoryID, filter, preferredFilters,
languageFilter, searchCrossFactionListings, advancedFilter, activityIDsFilter`, and
`AdvancedFilterOptions` is only role needs, `activities`, `minimumRating`, difficulty booleans
(`difficultyMythicPlus` is one flag) and playstyle. Raid-name rules work because activities are
enumerable IDs with readable `fullName`s; there is no activity ID for "+21 Ara-Kara". An addon must
filter the results itself.

## What a search result carries

`C_LFGList.GetSearchResultInfo` has no `keystoneLevel`. The nearest fields are
`leaderOverallDungeonScore`, `requiredDungeonScore` and `leaderDungeonScoreInfo.bestRunLevel`, and
`bestRunLevel` is the leader's personal best on that dungeon ever, not this group's key. Premade
Groups Filter (`0xbs/premade-groups-filter`) concedes the same: it errors on filter expressions
referencing `name`/`comment`, and its on-screen "+N" badge is `bestRunLevel`. 
`GetOwnedKeystoneActivityAndGroupAndLevel` is your own bag, not other players'. So any keystone
rule would be a leader-quality filter wearing a key-level costume; say so in the UI if one ships.

## Activity taxonomy

Ground truth is the DB2 table `https://wago.tools/db2/GroupFinderActivity/csv`. An activity ID names
one instance at one difficulty, never a boss and never a key level: `2005,"The Tidebound Grotto
(Mythic)",Mythic,3`. A raid is three or four rows (Normal/Heroic/Mythic/LFR); M+ is one row per
dungeon with no level (`180,"Iron Docks (Mythic Keystone)",Mythic+,2`); no row's name contains `+N`.
So a rule word aimed at a boss name cannot match. The `ShortName_lang` of a raid row is just the
difficulty ("Mythic").

`LFGListInfoDocumentation.lua` (Gethe/wow-ui-source) is incomplete, so absence from it is not proof
an API does not exist: `C_LFGList.GetSearchResultEncounterInfo` (the encounters a listed group has
already killed) is missing there yet called by Blizzard's `Blizzard_GroupFinder/Mainline/LFGList.lua`.
Check the consuming FrameXML before concluding an API is absent.

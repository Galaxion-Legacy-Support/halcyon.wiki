# Halcyon Script Functions

Halcyon adds 134 script functions of its own to LSL: 81 starting with `iw` (from InWorldz) and 53 starting with `bot` for scripted bots. Second Life doesn't have them, so they work only on Halcyon grids.

Each entry gives the function's signature and what it does, described from Halcyon's code. Constants such as `IW_MATCH_EQUAL` are built in, like Second Life's own. *Untested* on current systems unless marked otherwise.

For Second Life's standard functions, see [LSL Function Support](LSL-Function-Support).

## Contents

- [Numbers](#numbers)
- [Text](#text)
- [Lists](#lists)
- [Time](#time)
- [Region and environment](#region-and-environment)
- [Objects and links](#objects-and-links)
- [Rezzing](#rezzing)
- [Inventory](#inventory)
- [Notecards](#notecards)
- [Avatars and groups](#avatars-and-groups)
- [Bots](#bots)

## Numbers

### iwIntRand

```lsl
integer iwIntRand(integer max)
```

A random integer from 0 to `max`, inclusive. A negative `max` gives a number from `max` to 0.

### iwIntRandRange

```lsl
integer iwIntRandRange(integer min, integer max)
```

A random integer between `min` and `max`, both inclusive. The bounds can be given in either order.

### iwFrandRange

```lsl
float iwFrandRange(float min, float max)
```

A random float between `min` and `max`. The bounds can be given in either order.

### iwClampInt

```lsl
integer iwClampInt(integer value, integer min, integer max)
```

`value`, limited to the range `min` to `max`. The bounds can be given in either order.

### iwClampFloat

```lsl
float iwClampFloat(float value, float min, float max)
```

`value`, limited to the range `min` to `max`. The bounds can be given in either order.

## Text

### iwChar2Int

```lsl
integer iwChar2Int(string src, integer index)
```

The character code (0 to 65535) of the character at `index` in `src`. A negative index counts back from the end. Returns 0 if the index is out of range.

### iwInt2Char

```lsl
string iwInt2Char(integer num)
```

A one-character string for the character code `num`. Returns an empty string for codes outside 0 to 65535.

### iwSubStringIndex

```lsl
integer iwSubStringIndex(string source, string pattern, integer offset, integer isCaseSensitive)
```

Where `pattern` first appears in `source`, searching from `offset`, or -1 if it doesn't. Set `isCaseSensitive` to 0 to ignore case.

### iwReplaceString

```lsl
string iwReplaceString(string str, string pattern, string replacement)
```

`str` with every `pattern` replaced by `replacement`. An empty replacement removes the pattern. If the pattern or the replacement is longer than 1,024 characters, `str` comes back unchanged.

### iwFormatString

```lsl
string iwFormatString(string str, list values)
```

Fills numbered placeholders in `str` from `values`: `{0}` with the first value, `{1}` with the second, and so on. It stops at the first number that doesn't appear in `str`. Each value is cut to 1,023 characters; if the result passes 32,768 characters, the function reports an error and returns an empty string. Long strings make the script pause briefly.

### iwReverseString

```lsl
string iwReverseString(string src)
```

`src` with its characters in reverse order.

### iwMatchString

```lsl
integer iwMatchString(string str, string pattern, integer matchType)
```

Compares `str` with `pattern`. `matchType` is one of: `IW_MATCH_INCLUDE` (contains), `IW_MATCH_EQUAL`, `IW_MATCH_HEAD` (starts with), `IW_MATCH_TAIL` (ends with), `IW_MATCH_REGEX` (the whole string matches a regular expression), `IW_MATCH_COUNT` (how many times the pattern appears) or `IW_MATCH_COUNT_REGEX` (how many matches of a regular expression). Returns 1 or 0, or the count.

### iwVerifyType

```lsl
integer iwVerifyType(string str, integer type)
```

Whether `str` can be read as the given type: `TYPE_INTEGER`, `TYPE_FLOAT`, `TYPE_STRING` (always 1), `TYPE_KEY`, `TYPE_VECTOR` or `TYPE_ROTATION`. Returns 1 or 0, or -1 for an unknown type. With `type` 0 it returns the first type that fits, in the order integer, float, key, vector, rotation, and `TYPE_STRING` if none does.

### iwParseString2List

```lsl
list iwParseString2List(string src, list separators, list spacers, list args)
```

Splits `str` like `llParseString2List`, with options given as name and value pairs in the last list: `"keepnulls"` (1 keeps empty entries), `"trimstrings"` (0 to 3, trimming spaces from entries), `"maxsplits"` (the most splits to make), `"capitalize"` and `"autocast"` (turn entries into numbers, keys, vectors and rotations where they fit).

### iwStringCodec

```lsl
string iwStringCodec(string str, string codec, integer operation, list extraParams)
```

Converts `str` between encodings. `operation` is 1 to encode, 0 to decode or 2 to check. Codecs include `base16`, `base64`, `base64-safe`, `base4096` (or `base4k`), `ascii`, `gzip` and `ascii-zip`; hashes `md5`, `sha-1`, `sha-256`, `sha-384` and `sha-512`; and `aes`, with its key and other settings given in `extraParams` as name and value pairs (`"input codec"` names the codec `str` is already in). Long strings make the script pause. **Don't rely on the `aes` codec to protect secrets** until a known problem with it is fixed.

### iwSHA256String

```lsl
string iwSHA256String(string src)
```

The SHA-256 hash of `src`, as lower-case hexadecimal.

### iwValidateURL

```lsl
integer iwValidateURL(string url)
```

1 if `url` is a complete `http` or `https` address, otherwise 0.

### iwNameToColor

```lsl
vector iwNameToColor(string name)
```

The colour with the given name (for example `"light blue"`; spaces and case don't matter) as an RGB vector from 0 to 1. Unknown names give black.

### iwColorConvert

```lsl
vector iwColorConvert(vector input, integer color1, integer color2)
```

Converts a colour between colour spaces. `color1` is the space `input` is in and `color2` the space wanted: `IW_COLORSPACE_RGB`, `IW_COLORSPACE_HSL` or `IW_COLORSPACE_HSV`.

## Lists

### iwReverseList

```lsl
list iwReverseList(list src, integer stride)
```

`src` in reverse order. With `stride` above 1, strides are kept together: the list is reversed in groups of `stride` entries. The list's length must divide by `stride`.

### iwListRemoveDuplicates

```lsl
list iwListRemoveDuplicates(list src)
```

`src` with repeated entries removed, keeping the first of each.

### iwListRemoveElements

```lsl
list iwListRemoveElements(list src, list elements, integer count, integer mode)
```

`src` with entries removed. With `mode` 0, it removes each place where the whole of `elements` appears in order; with any other mode, it removes every entry found in `elements`. `count` limits how many are removed (0 for no limit).

### iwListIncludesElements

```lsl
integer iwListIncludesElements(list src, list elements, integer any)
```

With `any` set to 1: 1 if any entry of `elements` is in `src`. Otherwise: 1 only if all of them are.

### iwMatchList

```lsl
integer iwMatchList(list list1, list list2, integer matchType)
```

Compares two lists: `IW_MATCH_EQUAL` (the same entries), `IW_MATCH_HEAD` (`list1` starts with `list2`) or `IW_MATCH_TAIL` (meant to test whether `list1` ends with `list2`). The other match types are not supported for lists. *Known bugs ([#129](https://github.com/Galaxion-Legacy-Support/halcyon/issues/129)): the tail comparison checks the wrong part of `list1`, and the check for empty lists tests only `list1`.*

## Time

### iwGetLocalTime

```lsl
integer iwGetLocalTime()
```

The current Unix time, adjusted to the region server's own time zone.

### iwGetLocalTimeOffset

```lsl
integer iwGetLocalTimeOffset()
```

The region server's time zone offset from UTC, in seconds.

### iwFormatTime

```lsl
string iwFormatTime(integer unixtime, integer isUTC, string format)
```

Formats a Unix time with a .NET date format string, for example `"yyyy-MM-dd HH:mm"`. An empty format gives `yyyy-MM-dd HH:mm:ss`. *Known bug: setting `isUTC` to 0 is meant to give local time, but the offset isn't applied, so the result is always UTC ([#128](https://github.com/Galaxion-Legacy-Support/halcyon/issues/128)).*

## Region and environment

### iwWind

```lsl
vector iwWind(vector offset)
```

The wind speed and direction at the object's position plus `offset`.

### iwSetWind

```lsl
iwSetWind(integer type, vector offset, vector speed)
```

Sets the wind at the object's position plus `offset`. Only works for estate managers and grid gods.

### iwGroundSurfaceNormal

```lsl
vector iwGroundSurfaceNormal(vector offset)
```

The direction the ground faces at the object's position plus `offset`.

### iwSetGround

```lsl
iwSetGround(integer x1, integer y1, integer x2, integer y2, float height)
```

Sets the terrain to `height` across the rectangle from (`x1`, `y1`) to (`x2`, `y2`), in metres. The owner needs permission to edit the terrain.

### iwHasParcelPowers

```lsl
integer iwHasParcelPowers(integer groupPower)
```

1 if the object's owner may do `operation` on the parcel the object is in, where `operation` is one of the `IW_POWER_*` group powers.

### iwCheckRezError

```lsl
integer iwCheckRezError(vector offset, integer isTemp, integer landImpact)
```

Whether the owner could rez an object at `pos`, without rezzing one: `IW_REZ_OK`, or a reason such as `IW_REZ_NOT_PERMITTED`, `IW_REZ_NO_LAND_PARCEL`, `IW_REZ_PARCEL_LAND_IMPACT` or `IW_REZ_REGION_LAND_IMPACT`. `landImpact` is the size of the object to check, and `isTemp` whether it would be temporary.

## Objects and links

### iwGetAngularVelocity

```lsl
vector iwGetAngularVelocity()
```

The object's angular velocity, as reported by physics.

### iwGetObjectMassMKS

```lsl
float iwGetObjectMassMKS(key id)
```

The mass of the object or avatar with key `id`, in kilograms.

### iwGetWorldBoundingBox

```lsl
list iwGetWorldBoundingBox(key object)
```

The bounding box of the object with key `obj`, in region coordinates.

### iwGetLastOwner

```lsl
key iwGetLastOwner()
```

The key of the object's previous owner.

### iwSearchLinksByName

```lsl
list iwSearchLinksByName(string pattern, integer matchType, integer linksOnly)
```

The link numbers of the prims whose names match `pattern` (using `IW_MATCH_INCLUDE` to `IW_MATCH_REGEX`), in link order. Unless `linksOnly` is 1, each link number is followed by the prim's name. An empty pattern matches every prim.

### iwSearchLinksByDesc

```lsl
list iwSearchLinksByDesc(string pattern, integer matchType, integer linksOnly)
```

As `iwSearchLinksByName`, matching prim descriptions instead of names.

### iwLinkTargetOmega

```lsl
iwLinkTargetOmega(integer linkeNumber, vector axis, float spinRate, float gain)
```

`llTargetOmega` for another prim, or prims, in the linkset.

### iwStandTarget

```lsl
iwStandTarget(vector offset, rotation rot)
```

Where an avatar is placed when it stands up from this prim: an offset and rotation from the prim.

### iwLinkStandTarget

```lsl
iwLinkStandTarget(integer linknum, vector offset, rotation rot)
```

As `iwStandTarget`, for another prim in the linkset.

### iwAvatarOnLink

```lsl
key iwAvatarOnLink(integer linknumber)
```

The key of the avatar sitting on the given prim, or `NULL_KEY`.

### iwStartLinkAnimation

```lsl
iwStartLinkAnimation(integer link, string anim)
```

Starts an animation kept in another prim's inventory, as `llStartAnimation` does for the script's own prim. Needs the same animation permission.

### iwStopLinkAnimation

```lsl
iwStopLinkAnimation(integer link, string anim)
```

Stops an animation started with `iwStartLinkAnimation`.

## Rezzing

### iwRezObject

```lsl
key iwRezObject(string name, vector pos, vector vel, rotation rot, integer param)
```

As `llRezObject`, but returns the key of the new object. The position must be within 10 m.

### iwRezAtRoot

```lsl
key iwRezAtRoot(string name, vector pos, vector vel, rotation rot, integer param)
```

As `llRezAtRoot`, but returns the key of the new object. The position must be within 10 m.

### iwRezPrim

```lsl
key iwRezPrim(list primParams, list particleSystem, list inventoryList, vector pos, vector vel, rotation rot, integer param)
```

Creates a new prim from scratch and returns its key. `primParams` sets it up as `llSetPrimitiveParams` would, `particleSystem` gives it a particle system, and `inventory` names items in this prim's inventory to copy into it.

## Inventory

### iwGetLinkInventoryNumber

```lsl
integer iwGetLinkInventoryNumber(integer linknumber, integer type)
```

`llGetInventoryNumber` for another prim. With a link constant such as `LINK_SET`, the counts of all matching prims are added together.

### iwGetLinkInventoryName

```lsl
string iwGetLinkInventoryName(integer linknumber, integer type, integer number)
```

`llGetInventoryName` for another prim.

### iwGetLinkInventoryKey

```lsl
string iwGetLinkInventoryKey(integer linknumber, string name)
```

`llGetInventoryKey` for another prim.

### iwGetLinkInventoryDesc

```lsl
string iwGetLinkInventoryDesc(integer linknumber, string name)
```

The description of an item in another prim's inventory.

### iwGetLinkInventoryCreator

```lsl
string iwGetLinkInventoryCreator(integer linknumber, string name)
```

`llGetInventoryCreator` for another prim.

### iwGetLinkInventoryLastOwner

```lsl
key iwGetLinkInventoryLastOwner(integer linknumber, string name)
```

The previous owner of an item in another prim's inventory.

### iwGetLinkInventoryType

```lsl
integer iwGetLinkInventoryType(integer linknumber, string name)
```

`llGetInventoryType` for another prim.

### iwGetLinkInventoryPermMask

```lsl
integer iwGetLinkInventoryPermMask(integer linknumber, string name, integer mask)
```

`llGetInventoryPermMask` for another prim. With a link constant covering several prims, only the permissions they all share are returned.

### iwSearchInventory

```lsl
list iwSearchInventory(integer type, string pattern, integer matchtype)
```

The names of items in this prim's inventory of `type` whose names match `pattern` (`IW_MATCH_INCLUDE` to `IW_MATCH_REGEX`).

### iwSearchLinkInventory

```lsl
list iwSearchLinkInventory(integer link, integer type, string pattern, integer matchtype)
```

As `iwSearchInventory`, in another prim.

### iwGiveLinkInventory

```lsl
iwGiveLinkInventory(integer linknumber, key target, string name)
```

`llGiveInventory` from another prim's inventory. The script pauses for 2 seconds.

### iwGiveLinkInventoryList

```lsl
iwGiveLinkInventoryList(integer linknumber, key target, string folder, list inventory)
```

`llGiveInventoryList` from another prim's inventory. The script pauses for 3 seconds.

### iwDeliverInventory

```lsl
integer iwDeliverInventory(integer linknumber, key target, string name)
```

Gives an item from a prim's inventory with only a short pause, and returns whether it was delivered: `IW_DELIVER_OK`, or a reason it wasn't, such as `IW_DELIVER_BADKEY`, `IW_DELIVER_MUTED`, `IW_DELIVER_ITEM` or `IW_DELIVER_PERM`.

### iwDeliverInventoryList

```lsl
integer iwDeliverInventoryList(integer linknumber, key target, string folder, list inventory)
```

As `iwDeliverInventory`, for a list of items delivered into a new folder.

### iwRemoveLinkInventory

```lsl
iwRemoveLinkInventory(integer linknumber, string name)
```

`llRemoveInventory` for another prim, or prims.

### iwRemoteLoadScriptPin

```lsl
integer iwRemoteLoadScriptPin(key target, string name, integer pin, integer running, integer start_param)
```

As `llRemoteLoadScriptPin`, but returns a result: `IW_REMOTELOAD_SUCCESS`, `IW_REMOTELOAD_FAILURE`, `IW_REMOTELOAD_BAD_PIN` or `IW_REMOTELOAD_NO_PIN`.

## Notecards

### iwGetNotecardSegment

```lsl
key iwGetNotecardSegment(string name, integer line, integer startOffset, integer maxLength)
```

Reads part of a line of a notecard: up to `maxLength` characters from `startOffset`. Like `llGetNotecardLine`, the text arrives in a `dataserver` event; the function returns the request's key. This lets scripts read lines longer than `llGetNotecardLine` allows.

### iwGetLinkNotecardLine

```lsl
key iwGetLinkNotecardLine(integer linknumber, string name, integer line)
```

`llGetNotecardLine` for a notecard in another prim.

### iwGetLinkNotecardSegment

```lsl
key iwGetLinkNotecardSegment(integer linknumber, string name, integer line, integer startOffset, integer maxLength)
```

`iwGetNotecardSegment` for a notecard in another prim.

### iwGetLinkNumberOfNotecardLines

```lsl
key iwGetLinkNumberOfNotecardLines(integer linknumber, string name)
```

`llGetNumberOfNotecardLines` for a notecard in another prim. The link number must name a single prim.

### iwMakeNotecard

```lsl
iwMakeNotecard(string name, list data)
```

Creates a notecard called `name` in this prim's inventory, one list entry per line. Notecards over 64 KB aren't made. The script pauses for 5 seconds.

## Avatars and groups

### iwAvatarName2Key

```lsl
key iwAvatarName2Key(string firstName, string lastName)
```

The key of the avatar with this name, or `NULL_KEY`. An empty last name means `Resident`. The script waits for the answer: briefly if the avatar is in the region, about a second if the user server must be asked.

### iwGetAgentData

```lsl
string iwGetAgentData(key id, integer data)
```

Information about an avatar, returned straight away rather than through a `dataserver` event. `data` takes the same values as `llRequestAgentData`, plus `DATA_ACCOUNT_TYPE`.

### iwIsPlusUser

```lsl
integer iwIsPlusUser(key id)
```

1 if the avatar has the grid's paid ("plus") account type.

### iwGetAgentList

```lsl
list iwGetAgentList(integer id, vector minPos, vector maxPos, list params)
```

The avatars in the region (`AGENT_LIST_REGION`), in this parcel (`AGENT_LIST_PARCEL`), or on land of this parcel's owner (`AGENT_LIST_PARCEL_OWNER`), limited to the box from `minPos` to `maxPos`. The last list chooses what is returned for each avatar.

### iwGetAppearanceParam

```lsl
integer iwGetAppearanceParam(key avatarKey, integer whichParam)
```

One of an avatar's appearance settings, from 0 to 255, by its index; -1 gives the number of settings. Returns -1 if the avatar isn't in the region. `IW_APPEARANCE_GENDER` is the index for gender.

### iwTeleportAgent

```lsl
iwTeleportAgent(string agent, string region, vector pos, vector lookat)
```

Teleports an avatar to `pos` in `region` (an empty region means this one), facing `lookat`. Needs the avatar's teleport permission.

### iwRequestAnimationData

```lsl
key iwRequestAnimationData(string name)
```

Details of an animation in this prim's inventory, delivered in a `dataserver` event: its priority, whether it loops, its length, and its loop in and out points, among others. Returns the request's key.

### iwActiveGroup

```lsl
integer iwActiveGroup(key agentId, key groupId)
```

1 if `group` is the avatar `target`'s active group.

### iwDetectedBot

```lsl
key iwDetectedBot()
```

In a detection event, the key of the bot detected, or an empty string if it wasn't a bot.

### iwGroupInvite

```lsl
integer iwGroupInvite(key group, key user, string rolename)
```

Invites an avatar to a group, into the role named (the `Everyone` role if empty). The script's owner must also be its creator. Returns `IW_SUCCESS` or an `IWERR_*` code.

### iwGroupEject

```lsl
integer iwGroupEject(key group, key user)
```

Removes an avatar from a group. The script's owner must also be its creator. Returns `IW_SUCCESS` or an `IWERR_*` code.

### iwGiveMoney

```lsl
key iwGiveMoney(key destination, integer amount)
```

As `llGiveMoney`, but returns the result of the payment straight away instead of in a `transaction_result` event.

## Bots

Bots are scripted avatars that a script creates, dresses, moves and speaks through. Full descriptions of these functions are coming; for now, their signatures:

```lsl
botAddTag(key botID, string tag)
botChangeOutfit(key botID, string outfitName)
botChangeOwner(key botID, key newOwnerID)
key botCreateBot(string firstName, string lastName, string outfitName, vector startPosition, integer options)
botDeregisterFromCollisionEvents(key botID)
botDeregisterFromNavigationEvents(key botID)
integer botFollowAvatar(key botID, key avatar, list options)
list botGetAllBotsInRegion()
list botGetAllMyBotsInRegion()
list botGetBotOutfits()
list botGetBotTags(key botID)
list botGetBotsWithTag(string tag)
string botGetName(key botID)
key botGetOwner(string botID)
vector botGetPos(key botID)
list botGetProfileParams(key botID, list profileParams)
botGiveInventory(key botID, key destination, string inventory)
integer botHasTag(key botID, string tag)
integer botIsBot(key userID)
integer botListen(key botID, integer channel, string name, key id, string msg)
botMessageLinked(key botID, integer num, string msg, key id)
botPauseMovement(key botID)
botRegisterForCollisionEvents(key botID)
botRegisterForNavigationEvents(key botID)
botRemoveBotsWithTag(string tag)
botRemoveOutfit(string outfitName)
botRemoveTag(key botID, string tag)
botResumeMovement(key botID)
botSay(key botID, integer channel, string message)
list botSearchBotOutfits(string pattern, integer matchType, integer start, integer end)
botSendInstantMessage(key botID, key userID, string message)
botSensor(key botID, string name, key id, integer type, float range, float arc)
botSensorRemove()
botSensorRepeat(string botID, string name, string id, integer type, float range, float arc, float rate)
botSetMovementSpeed(key botID, float speed)
botSetNavigationPoints(key botID, list positions, list movementTypes, list options)
botSetOutfit(string outfitName)
botSetProfile(key botID, string aboutText, string email, string firstLifeAboutText, string firstLifeImageUUID, string imageUUID, string profileURL)
botSetProfileParams(key botID, list profileParams)
botSetRotation(key botID, rotation rotation)
botShout(key botID, integer channel, string message)
botSitObject(key botID, key objectID)
botStandUp(key botID)
botStartAnimation(key botID, string animation)
botStartTyping(key botID)
botStopAnimation(key botID, string animation)
botStopMovement(key botID)
botStopTyping(key botID)
botTeleportTo(key botID, vector position)
botTouchObject(key botID, key objectID)
botWanderWithin(key botID, vector origin, float xDistance, float yDistance, list options)
botWhisper(key botID, integer channel, string message)
```

Results such as `BOT_SUCCESS`, `BOT_NOT_FOUND` and `BOT_ERROR`, and options such as `BOT_ALLOW_RUNNING` and `BOT_TRAVELMODE_WALK`, are built-in constants.


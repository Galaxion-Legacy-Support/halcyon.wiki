# LSL Function Support

How Halcyon's script engine, Phlox, compares with Second Life's LSL. Checked on 25 November 2026 against Second Life's published function list, which has 525 functions and 43 events.

| | Functions |
| --- | --- |
| Supported | 371 |
| Present but not working (stubs) | 26 |
| Missing | 128 |

Supported means Phlox compiles the function and Halcyon runs it. It doesn't promise every detail matches Second Life: known differences are in the issue tracker. Halcyon also has 134 functions of its own; see [Halcyon Script Functions](Halcyon-Script-Functions).

## Missing functions

Each group is tracked by an issue. The overall list is [#127](https://github.com/Galaxion-Legacy-Support/halcyon/issues/127).

| Group | Functions | Issue |
| --- | --- | --- |
| linkset data functions | `llLinksetDataAvailable`, `llLinksetDataCountFound`, `llLinksetDataCountKeys`, `llLinksetDataDelete`, `llLinksetDataDeleteFound`, `llLinksetDataDeleteProtected`, `llLinksetDataFindKeys`, `llLinksetDataListKeys`, `llLinksetDataRead`, `llLinksetDataReadProtected`, `llLinksetDataReset`, `llLinksetDataWrite`, `llLinksetDataWriteProtected` | [#87](https://github.com/Galaxion-Legacy-Support/halcyon/issues/87) |
| damage and health functions (combat) | `llAdjustDamage`, `llDamage`, `llDetectedDamage`, `llGetHealth` | [#104](https://github.com/Galaxion-Legacy-Support/halcyon/issues/104) |
| pathfinding characters | `llCreateCharacter`, `llDeleteCharacter`, `llEvade`, `llExecCharacterCmd`, `llFleeFrom`, `llGetClosestNavPoint`, `llGetStaticPath`, `llNavigateTo`, `llPatrolPoints`, `llPursue`, `llUpdateCharacter`, `llWanderWithin` | [#105](https://github.com/Galaxion-Legacy-Support/halcyon/issues/105) |
| Experiences | `llAgentInExperience`, `llCreateKeyValue`, `llDataSizeKeyValue`, `llDeleteKeyValue`, `llGetExperienceDetails`, `llGetExperienceErrorMessage`, `llKeyCountKeyValue`, `llKeysKeyValue`, `llReadKeyValue`, `llReplaceAgentEnvironment`, `llRequestExperiencePermissions`, `llSetAgentEnvironment`, `llUpdateKeyValue` | [#106](https://github.com/Galaxion-Legacy-Support/halcyon/issues/106) |
| environment functions (day cycles, sun and moon) | `llGetDayLength`, `llGetDayOffset`, `llGetEnvironment`, `llGetMoonDirection`, `llGetMoonRotation`, `llGetRegionDayLength`, `llGetRegionDayOffset`, `llGetRegionMoonDirection`, `llGetRegionMoonRotation`, `llGetRegionSunDirection`, `llGetRegionSunRotation`, `llGetRegionTimeOfDay`, `llGetSunRotation`, `llReplaceEnvironment`, `llSetEnvironment` | [#107](https://github.com/Galaxion-Legacy-Support/halcyon/issues/107) |
| PBR (glTF) material functions | `llGetRenderMaterial`, `llSetRenderMaterial`, `llSetLinkRenderMaterial`, `llSetLinkGLTFOverrides`, `llIsLinkGLTFMaterial`, `llLinear2sRGB`, `llsRGB2Linear` | [#108](https://github.com/Galaxion-Legacy-Support/halcyon/issues/108) |
| Animesh object animations | `llStartObjectAnimation`, `llStopObjectAnimation`, `llGetObjectAnimationNames` | [#44](https://github.com/Galaxion-Legacy-Support/halcyon/issues/44) |
| string, list and hashing functions | `llChar`, `llOrd`, `llReplaceSubString`, `llComputeHash`, `llHash`, `llHMAC`, `llSHA256String`, `llSignRSA`, `llVerifyRSA`, `llXorBase64`, `llList2ListSlice`, `llListFindListNext`, `llListFindStrided`, `llListSortStrided` | [#110](https://github.com/Galaxion-Legacy-Support/halcyon/issues/110) |
| notecard and inventory functions | `llGetNotecardLineSync`, `llFindNotecardTextCount`, `llFindNotecardTextSync`, `llGetInventoryAcquireTime`, `llGetInventoryDesc`, `llGiveAgentInventory` | [#111](https://github.com/Galaxion-Legacy-Support/halcyon/issues/111) |
| link sound functions and unfinished sound functions | `llLinkPlaySound`, `llLinkStopSound`, `llLinkAdjustSoundVolume`, `llLinkSetSoundQueueing`, `llLinkSetSoundRadius` | [#112](https://github.com/Galaxion-Legacy-Support/halcyon/issues/112) |
| rezzing and object functions | `llRezObjectWithParams`, `llDerezObject`, `llDetectedRezzer`, `llGetStartString`, `llTransferOwnership`, `llGetObjectLinkKey`, `llGetAttachedListFiltered` | [#113](https://github.com/Galaxion-Legacy-Support/halcyon/issues/113) |
| sit flag functions | `llGetLinkSitFlags`, `llSetLinkSitFlags`, `llSitOnLink` | [#114](https://github.com/Galaxion-Legacy-Support/halcyon/issues/114) |
| llTeleportAgentGlobalCoords | `llTeleportAgent`, `llTeleportAgentGlobalCoords` | [#59](https://github.com/Galaxion-Legacy-Support/halcyon/issues/59) |
| agent functions | `llSetAgentRot`, `llIsFriend`, `llName2Key`, `llRequestUserKey`, `llGetVisualParams`, `llMapBeacon` | [#115](https://github.com/Galaxion-Legacy-Support/halcyon/issues/115) |
| camera, HUD and game controller functions | `llGetCameraAspect`, `llGetCameraFOV`, `llOpenFloater`, `llWorldPosToHUD` | [#116](https://github.com/Galaxion-Legacy-Support/halcyon/issues/116) |
| resizer functions | `llGetMaxScaleFactor`, `llGetMinScaleFactor`, `llScaleByFactor` | [#39](https://github.com/Galaxion-Legacy-Support/halcyon/issues/39) |
| memory profiling functions | `llGetSPMaxMemory`, `llScriptProfiler` | [#42](https://github.com/Galaxion-Legacy-Support/halcyon/issues/42) |
| region functions | `llSetGroundTexture`, `llTargetedEmail`, `llGetSimStats` | [#117](https://github.com/Galaxion-Legacy-Support/halcyon/issues/117) |

Not planned: `llClearExperience`, `llClearExperiencePermissions`, `llGetExperienceList`, `llRemoteDataSetRegion`, `llRemoteLoadScript`, `llSetExperienceKey`. Second Life keeps these for its own use or has deprecated them.

## Missing events

| Event | Issue |
| --- | --- |
| `linkset_data` | [#87](https://github.com/Galaxion-Legacy-Support/halcyon/issues/87) |
| `on_damage` | [#104](https://github.com/Galaxion-Legacy-Support/halcyon/issues/104) |
| `final_damage` | [#104](https://github.com/Galaxion-Legacy-Support/halcyon/issues/104) |
| `on_death` | [#104](https://github.com/Galaxion-Legacy-Support/halcyon/issues/104) |
| `path_update` | [#105](https://github.com/Galaxion-Legacy-Support/halcyon/issues/105) |
| `experience_permissions` | [#106](https://github.com/Galaxion-Legacy-Support/halcyon/issues/106) |
| `experience_permissions_denied` | [#106](https://github.com/Galaxion-Legacy-Support/halcyon/issues/106) |
| `game_control` | [#116](https://github.com/Galaxion-Legacy-Support/halcyon/issues/116) |

## Stubs

These compile, but do nothing except log a message.

| Function | Issue |
| --- | --- |
| `llSetDamage` | [#104](https://github.com/Galaxion-Legacy-Support/halcyon/issues/104) |
| `llGetAnimationOverride` | [#109](https://github.com/Galaxion-Legacy-Support/halcyon/issues/109) |
| `llSetAnimationOverride` | [#109](https://github.com/Galaxion-Legacy-Support/halcyon/issues/109) |
| `llResetAnimationOverride` | [#109](https://github.com/Galaxion-Legacy-Support/halcyon/issues/109) |
| `llLoopSoundMaster` | [#112](https://github.com/Galaxion-Legacy-Support/halcyon/issues/112) |
| `llLoopSoundSlave` | [#112](https://github.com/Galaxion-Legacy-Support/halcyon/issues/112) |
| `llPlaySoundSlave` | [#112](https://github.com/Galaxion-Legacy-Support/halcyon/issues/112) |
| `llTriggerSoundLimited` | [#112](https://github.com/Galaxion-Legacy-Support/halcyon/issues/112) |
| `llGodLikeRezObject` | [#41](https://github.com/Galaxion-Legacy-Support/halcyon/issues/41) |
| `llSetInventoryPermMask` | [#41](https://github.com/Galaxion-Legacy-Support/halcyon/issues/41) |
| `llCollisionFilter` | [#118](https://github.com/Galaxion-Legacy-Support/halcyon/issues/118) |
| `llGetCenterOfMass` | [#118](https://github.com/Galaxion-Legacy-Support/halcyon/issues/118) |

Second Life has deprecated these, and they do nothing there either: `llCollisionSprite`, `llMakeExplosion`, `llMakeFire`, `llMakeFountain`, `llMakeSmoke`, `llPointAt`, `llRefreshPrimURL`, `llReleaseCamera`, `llSetPrimURL`, `llSound`, `llSoundPreload`, `llStopPointAt`, `llTakeCamera`, `llXorBase64Strings`.

## Supported functions

<details><summary>All 371 supported functions</summary>

`llAbs`, `llAcos`, `llAddToLandBanList`, `llAddToLandPassList`, `llAdjustSoundVolume`, `llAllowInventoryDrop`, `llAngleBetween`, `llApplyImpulse`, `llApplyRotationalImpulse`, `llAsin`, `llAtan2`, `llAttachToAvatar`, `llAttachToAvatarTemp`, `llAvatarOnLinkSitTarget`, `llAvatarOnSitTarget`, `llAxes2Rot`, `llAxisAngle2Rot`, `llBase64ToInteger`, `llBase64ToString`, `llBreakAllLinks`, `llBreakLink`, `llCSV2List`, `llCastRay`, `llCeil`, `llClearCameraParams`, `llClearLinkMedia`, `llClearPrimMedia`, `llCloseRemoteDataChannel`, `llCloud`, `llCollisionSound`, `llCos`, `llCreateLink`, `llDeleteSubList`, `llDeleteSubString`, `llDetachFromAvatar`, `llDetectedGrab`, `llDetectedGroup`, `llDetectedKey`, `llDetectedLinkNumber`, `llDetectedName`, `llDetectedOwner`, `llDetectedPos`, `llDetectedRot`, `llDetectedTouchBinormal`, `llDetectedTouchFace`, `llDetectedTouchNormal`, `llDetectedTouchPos`, `llDetectedTouchST`, `llDetectedTouchUV`, `llDetectedType`, `llDetectedVel`, `llDialog`, `llDie`, `llDumpList2String`, `llEdgeOfWorld`, `llEjectFromLand`, `llEmail`, `llEscapeURL`, `llEuler2Rot`, `llFabs`, `llFloor`, `llForceMouselook`, `llFrand`, `llGenerateKey`, `llGetAccel`, `llGetAgentInfo`, `llGetAgentLanguage`, `llGetAgentList`, `llGetAgentSize`, `llGetAlpha`, `llGetAndResetTime`, `llGetAnimation`, `llGetAnimationList`, `llGetAttached`, `llGetAttachedList`, `llGetBoundingBox`, `llGetCameraPos`, `llGetCameraRot`, `llGetColor`, `llGetCreator`, `llGetDate`, `llGetDisplayName`, `llGetEnergy`, `llGetEnv`, `llGetForce`, `llGetFreeMemory`, `llGetFreeURLs`, `llGetGMTclock`, `llGetGeometricCenter`, `llGetHTTPHeader`, `llGetInventoryCreator`, `llGetInventoryKey`, `llGetInventoryName`, `llGetInventoryNumber`, `llGetInventoryPermMask`, `llGetInventoryType`, `llGetKey`, `llGetLandOwnerAt`, `llGetLinkKey`, `llGetLinkMedia`, `llGetLinkName`, `llGetLinkNumber`, `llGetLinkNumberOfSides`, `llGetLinkPrimitiveParams`, `llGetListEntryType`, `llGetListLength`, `llGetLocalPos`, `llGetLocalRot`, `llGetMass`, `llGetMassMKS`, `llGetMemoryLimit`, `llGetNextEmail`, `llGetNotecardLine`, `llGetNumberOfNotecardLines`, `llGetNumberOfPrims`, `llGetNumberOfSides`, `llGetObjectDesc`, `llGetObjectDetails`, `llGetObjectMass`, `llGetObjectName`, `llGetObjectPermMask`, `llGetObjectPrimCount`, `llGetOmega`, `llGetOwner`, `llGetOwnerKey`, `llGetParcelDetails`, `llGetParcelFlags`, `llGetParcelMaxPrims`, `llGetParcelMusicURL`, `llGetParcelPrimCount`, `llGetParcelPrimOwners`, `llGetPermissions`, `llGetPermissionsKey`, `llGetPhysicsMaterial`, `llGetPos`, `llGetPrimMediaParams`, `llGetPrimitiveParams`, `llGetRegionAgentCount`, `llGetRegionCorner`, `llGetRegionFPS`, `llGetRegionFlags`, `llGetRegionName`, `llGetRegionTimeDilation`, `llGetRootPosition`, `llGetRootRotation`, `llGetRot`, `llGetScale`, `llGetScriptName`, `llGetScriptState`, `llGetSimulatorHostname`, `llGetStartParameter`, `llGetStatus`, `llGetSubString`, `llGetSunDirection`, `llGetTexture`, `llGetTextureOffset`, `llGetTextureRot`, `llGetTextureScale`, `llGetTime`, `llGetTimeOfDay`, `llGetTimestamp`, `llGetTorque`, `llGetUnixTime`, `llGetUsedMemory`, `llGetUsername`, `llGetVel`, `llGetWallclock`, `llGiveInventory`, `llGiveInventoryList`, `llGiveMoney`, `llGround`, `llGroundContour`, `llGroundNormal`, `llGroundRepel`, `llGroundSlope`, `llHTTPRequest`, `llHTTPResponse`, `llInsertString`, `llInstantMessage`, `llIntegerToBase64`, `llJson2List`, `llJsonGetValue`, `llJsonSetValue`, `llJsonValueType`, `llKey2Name`, `llLinkParticleSystem`, `llLinkSitTarget`, `llList2CSV`, `llList2Float`, `llList2Integer`, `llList2Json`, `llList2Key`, `llList2List`, `llList2ListStrided`, `llList2Rot`, `llList2String`, `llList2Vector`, `llListFindList`, `llListInsertList`, `llListRandomize`, `llListReplaceList`, `llListSort`, `llListStatistics`, `llListen`, `llListenControl`, `llListenRemove`, `llLoadURL`, `llLog`, `llLog10`, `llLookAt`, `llLoopSound`, `llMD5String`, `llManageEstateAccess`, `llMapDestination`, `llMessageLinked`, `llMinEventDelay`, `llModPow`, `llModifyLand`, `llMoveToTarget`, `llOffsetTexture`, `llOpenRemoteDataChannel`, `llOverMyLand`, `llOwnerSay`, `llParcelMediaCommandList`, `llParcelMediaQuery`, `llParseString2List`, `llParseStringKeepNulls`, `llParticleSystem`, `llPassCollisions`, `llPassTouches`, `llPlaySound`, `llPow`, `llPreloadSound`, `llPushObject`, `llRegionSay`, `llRegionSayTo`, `llReleaseControls`, `llReleaseURL`, `llRemoteDataReply`, `llRemoteLoadScriptPin`, `llRemoveFromLandBanList`, `llRemoveFromLandPassList`, `llRemoveInventory`, `llRemoveVehicleFlags`, `llRequestAgentData`, `llRequestDisplayName`, `llRequestInventoryData`, `llRequestPermissions`, `llRequestSecureURL`, `llRequestSimulatorData`, `llRequestURL`, `llRequestUsername`, `llResetLandBanList`, `llResetLandPassList`, `llResetOtherScript`, `llResetScript`, `llResetTime`, `llReturnObjectsByID`, `llReturnObjectsByOwner`, `llRezAtRoot`, `llRezObject`, `llRot2Angle`, `llRot2Axis`, `llRot2Euler`, `llRot2Fwd`, `llRot2Left`, `llRot2Up`, `llRotBetween`, `llRotLookAt`, `llRotTarget`, `llRotTargetRemove`, `llRotateTexture`, `llRound`, `llSHA1String`, `llSameGroup`, `llSay`, `llScaleTexture`, `llScriptDanger`, `llSendRemoteData`, `llSensor`, `llSensorRemove`, `llSensorRepeat`, `llSetAlpha`, `llSetAngularVelocity`, `llSetBuoyancy`, `llSetCameraAtOffset`, `llSetCameraEyeOffset`, `llSetCameraParams`, `llSetClickAction`, `llSetColor`, `llSetContentType`, `llSetForce`, `llSetForceAndTorque`, `llSetHoverHeight`, `llSetKeyframedMotion`, `llSetLinkAlpha`, `llSetLinkCamera`, `llSetLinkColor`, `llSetLinkMedia`, `llSetLinkPrimitiveParams`, `llSetLinkPrimitiveParamsFast`, `llSetLinkTexture`, `llSetLinkTextureAnim`, `llSetLocalRot`, `llSetMemoryLimit`, `llSetObjectDesc`, `llSetObjectName`, `llSetObjectPermMask`, `llSetParcelMusicURL`, `llSetPayPrice`, `llSetPhysicsMaterial`, `llSetPos`, `llSetPrimMediaParams`, `llSetPrimitiveParams`, `llSetRegionPos`, `llSetRemoteScriptAccessPin`, `llSetRot`, `llSetScale`, `llSetScriptState`, `llSetSitText`, `llSetSoundQueueing`, `llSetSoundRadius`, `llSetStatus`, `llSetText`, `llSetTexture`, `llSetTextureAnim`, `llSetTimerEvent`, `llSetTorque`, `llSetTouchText`, `llSetVehicleFlags`, `llSetVehicleFloatParam`, `llSetVehicleRotationParam`, `llSetVehicleType`, `llSetVehicleVectorParam`, `llSetVelocity`, `llShout`, `llSin`, `llSitTarget`, `llSleep`, `llSqrt`, `llStartAnimation`, `llStopAnimation`, `llStopHover`, `llStopLookAt`, `llStopMoveToTarget`, `llStopSound`, `llStringLength`, `llStringToBase64`, `llStringTrim`, `llSubStringIndex`, `llTakeControls`, `llTan`, `llTarget`, `llTargetOmega`, `llTargetRemove`, `llTeleportAgentHome`, `llTextBox`, `llToLower`, `llToUpper`, `llTransferLindenDollars`, `llTriggerSound`, `llUnSit`, `llUnescapeURL`, `llVecDist`, `llVecMag`, `llVecNorm`, `llVolumeDetect`, `llWater`, `llWhisper`, `llWind`, `llXorBase64StringsCorrect`

</details>

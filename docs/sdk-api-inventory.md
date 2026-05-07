# Nexconn ChatSDK Web API Inventory

- Docs source: `/Users/rongcloud/work/documentation/nexconn/docs/chatsdk-web`
- Markdown files scanned: `79`
- API/reference entries extracted: `692`
- Scope: extracted from markdown documentation only; verify against TypeScript package exports during UAT implementation.

## Browser UAT suitability legend

- `auto`: can likely be checked in browser without real connection or with simple constructor/factory checks
- `manual`: listener/event behavior needs interactive or multi-client verification
- `requires-auth`: needs initialized SDK plus valid token/server state
- `requires-server`: needs app server/admin API support
- `not-browser`: not suitable for browser runtime
- `unknown`: needs manual review

## Unique API / symbol index

| API / symbol | Package | Kind | Docs refs | UAT suitability |
| --- | --- | --- | ---: | --- |
| `AreaCode` | `@nexconn/chat` | `class/type/enum` | 2 | `auto, manual, unknown` |
| `AreaCode.BJ` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `AreaCode.NA` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `AreaCode.OM` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `AreaCode.SA` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `AreaCode.SG` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `BaseChannel` | `@nexconn/chat` | `class/type/enum` | 21 | `auto, manual, requires-auth, unknown` |
| `BaseChannel.createChannelsQuery` | `@nexconn/chat` | `method` | 5 | `auto` |
| `BaseChannel.createMessagesQuery` | `@nexconn/chat` | `method` | 13 | `auto, requires-auth` |
| `BaseChannel.createMessagesReadReceiptUsersQuery` | `@nexconn/chat` | `method` | 1 | `manual` |
| `BaseChannel.deleteChannels` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `BaseChannel.getChannelsUnreadCountByNoDisturbLevel` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `BaseChannel.getPinnedChannels` | `@nexconn/chat` | `method` | 1 | `manual` |
| `BaseChannel.getTotalUnreadCount` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `BaseChannel.updateMessage` | `@nexconn/chat` | `method` | 2 | `auto` |
| `ChannelHandler` | `@nexconn/chat` | `class/type/enum` | 10 | `manual, requires-auth` |
| `ChannelNoDisturbLevel` | `@nexconn/chat` | `class/type/enum` | 3 | `auto, unknown` |
| `ChannelNoDisturbLevel.ALL_MESSAGE` | `@nexconn/chat` | `method` | 2 | `manual, unknown` |
| `ChannelNoDisturbLevel.DEFAULT` | `@nexconn/chat` | `method` | 2 | `manual, unknown` |
| `ChannelNoDisturbLevel.MENTION` | `@nexconn/chat` | `method` | 2 | `manual, unknown` |
| `ChannelNoDisturbLevel.MENTION_ALL` | `@nexconn/chat` | `method` | 2 | `manual, unknown` |
| `ChannelNoDisturbLevel.MENTION_USERS` | `@nexconn/chat` | `method` | 2 | `manual, unknown` |
| `ChannelNoDisturbLevel.MUTED` | `@nexconn/chat` | `method` | 2 | `manual, unknown` |
| `ChannelType` | `@nexconn/chat` | `class/type/enum` | 4 | `manual, unknown` |
| `CommunityChannel` | `@nexconn/chat` | `class/type/enum` | 8 | `auto, requires-auth, unknown` |
| `CommunityChannel.getTotalUnreadCount` | `@nexconn/chat` | `method` | 2 | `requires-auth, unknown` |
| `CommunitySubChannel` | `@nexconn/chat` | `class/type/enum` | 16 | `auto, manual, requires-auth, unknown` |
| `ConnectionStatus` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `ConnectionStatusHandler` | `@nexconn/chat` | `class/type/enum` | 4 | `requires-auth` |
| `Date.now` | `@nexconn/chat` | `method` | 13 | `auto, requires-auth, unknown` |
| `DirectChannel` | `@nexconn/chat` | `class/type/enum` | 19 | `auto, manual, requires-auth, unknown` |
| `FriendAddEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `FriendApplicationStatusChangedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `FriendInfoChangedSyncEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `FriendRemoveEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `GroupChannel` | `@nexconn/chat` | `class/type/enum` | 12 | `auto, manual, requires-auth, unknown` |
| `GroupChannel.createGroup` | `@nexconn/chat` | `method` | 1 | `auto` |
| `GroupChannel.createGroupMembersByRoleQuery` | `@nexconn/chat` | `method` | 1 | `auto` |
| `GroupChannel.getGroupsInfo` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `GroupChannel.getJoinedGroups` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `GroupChannelHandler` | `@nexconn/chat` | `class/type/enum` | 1 | `manual, requires-auth` |
| `GroupMemberRole` | `@nexconn/chat` | `class/type/enum` | 1 | `auto` |
| `Helper` | `@nexconn/chat` | `class/type/enum` | 3 | `requires-auth` |
| `Helper.createSendImageMessageParams` | `@nexconn/chat` | `method` | 3 | `requires-auth` |
| `ImageMessageContent` | `@nexconn/chat` | `class/type/enum` | 2 | `manual` |
| `KICKED_OFFLINE_BY_OTHER_CLIENT` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `LogLevel` | `@nexconn/chat` | `class/type/enum` | 1 | `auto, unknown` |
| `LogLevel.WARN` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `MentionedType` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `Message` | `@nexconn/chat` | `class/type/enum` | 16 | `auto, manual, requires-auth, unknown` |
| `MessageBlockedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `MessageHandler` | `@nexconn/chat` | `class/type/enum` | 17 | `manual, requires-auth` |
| `MessageHandler.onMessageReceiptResponse` | `@nexconn/chat` | `method` | 1 | `manual` |
| `MessageMetadataDeletedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `MessageMetadataUpdatedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `MessageReadReceiptStatus` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `MessageType` | `@nexconn/chat` | `class/type/enum` | 5 | `auto, manual, requires-auth, unknown` |
| `MessageType.COMBINE` | `@nexconn/chat` | `method` | 1 | `auto` |
| `MessageType.FILE` | `@nexconn/chat` | `method` | 1 | `auto` |
| `MessageType.GIF` | `@nexconn/chat` | `method` | 1 | `auto` |
| `MessageType.HD_VOICE` | `@nexconn/chat` | `method` | 1 | `auto` |
| `MessageType.IMAGE` | `@nexconn/chat` | `method` | 1 | `auto` |
| `MessageType.LOCATION` | `@nexconn/chat` | `method` | 1 | `auto` |
| `MessageType.REFERENCE` | `@nexconn/chat` | `method` | 1 | `auto` |
| `MessageType.TEXT` | `@nexconn/chat` | `method` | 1 | `auto` |
| `NCDefault` | `@nexconn/chat` | `class/type/enum` | 5 | `auto, requires-auth, unknown` |
| `NCEngine` | `@nexconn/chat` | `class/type/enum` | 36 | `auto, manual, requires-auth, unknown` |
| `NCEngine.addChannelHandler` | `@nexconn/chat` | `method` | 10 | `manual, requires-auth` |
| `NCEngine.addConnectionStatusHandler` | `@nexconn/chat` | `method` | 4 | `requires-auth` |
| `NCEngine.addGroupChannelHandler` | `@nexconn/chat` | `method` | 1 | `manual, requires-auth` |
| `NCEngine.addMessageHandler` | `@nexconn/chat` | `method` | 17 | `manual, requires-auth` |
| `NCEngine.addOpenChannelHandler` | `@nexconn/chat` | `method` | 3 | `manual, requires-auth` |
| `NCEngine.addTagHandler` | `@nexconn/chat` | `method` | 2 | `manual, requires-auth` |
| `NCEngine.addTranslateHandler` | `@nexconn/chat` | `method` | 2 | `manual, requires-auth` |
| `NCEngine.addUserHandler` | `@nexconn/chat` | `method` | 3 | `manual, requires-auth` |
| `NCEngine.addUserSettingsHandler` | `@nexconn/chat` | `method` | 1 | `manual, requires-auth` |
| `NCEngine.connect` | `@nexconn/chat` | `method` | 6 | `requires-auth` |
| `NCEngine.disconnect` | `@nexconn/chat` | `method` | 3 | `requires-auth` |
| `NCEngine.initialize` | `@nexconn/chat` | `method` | 5 | `auto, manual, requires-auth` |
| `NCEngine.registerCustomMessages` | `@nexconn/chat` | `method` | 2 | `requires-auth` |
| `NCEngine.removeChannelHandler` | `@nexconn/chat` | `method` | 5 | `manual, requires-auth` |
| `NCEngine.removeConnectionStatusHandler` | `@nexconn/chat` | `method` | 2 | `requires-auth` |
| `NCEngine.removeGroupChannelHandler` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `NCEngine.removeMessageHandler` | `@nexconn/chat` | `method` | 4 | `manual, requires-auth` |
| `NCEngine.removeOpenChannelHandler` | `@nexconn/chat` | `method` | 3 | `manual, requires-auth` |
| `NCEngine.removeTagHandler` | `@nexconn/chat` | `method` | 2 | `manual, requires-auth` |
| `NCEngine.removeTranslateHandler` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `NCEngine.removeUserHandler` | `@nexconn/chat` | `method` | 3 | `manual, requires-auth` |
| `NCEngine.removeUserSettingsHandler` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `NCEngine.setNoDisturbTime` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NCEngine.translateModule` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NCEngine.translateModule.setAutoTranslateEnabled` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NCEngine.translateModule.setTranslationLanguage` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NCEngine.translateModule.translateMessages` | `@nexconn/chat` | `method` | 1 | `manual` |
| `NCEngine.userModule.acceptFriendApplication` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NCEngine.userModule.addFriend` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `NCEngine.userModule.getFriendsInfo` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NCEngine.userModule.getMyUserProfile` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NCEngine.userModule.getUserProfiles` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NCEngine.userModule.refuseFriendApplication` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NCEngine.userModule.removeFriends` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NCEngine.userModule.subscribeEvent` | `@nexconn/chat` | `method` | 1 | `manual` |
| `NCEngine.userModule.unsubscribeEvent` | `@nexconn/chat` | `method` | 1 | `manual` |
| `NCEngine.userModule.updateMyUserProfile` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NoDisturbTimeLevel` | `@nexconn/chat` | `class/type/enum` | 1 | `unknown` |
| `NoDisturbTimeLevel.DEFAULT` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NoDisturbTimeLevel.MENTION` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `NoDisturbTimeLevel.MUTED` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `Nonce` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `OpenChannel` | `@nexconn/chat` | `class/type/enum` | 10 | `auto, manual, requires-auth, unknown` |
| `OpenChannel.createOpenChannelMessagesQuery` | `@nexconn/chat` | `method` | 2 | `auto` |
| `OpenChannelDestroyedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `OpenChannelEnterFailedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `OpenChannelEnteredEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `OpenChannelExitedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `OpenChannelHandler` | `@nexconn/chat` | `class/type/enum` | 3 | `manual, requires-auth` |
| `OpenChannelMetadataChangedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `OpenChannelMetadataSyncedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `OpenChannelNotifyMultiLoginSyncEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `OpenChannelParticipantBannedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `OpenChannelParticipantChangedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `OpenChannelParticipantMutedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `SendMessageParams` | `@nexconn/chat` | `class/type/enum` | 3 | `requires-auth` |
| `SendTextMessageParams` | `@nexconn/chat` | `class/type/enum` | 10 | `requires-auth` |
| `Signature` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `StreamMessageDeltaEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `unknown` |
| `SubscribeType` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `SubscriptionChangedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `SubscriptionChangedOnOtherDevicesEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `SubscriptionSyncCompletedEvent` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `T` | `@nexconn/chat` | `class/type/enum` | 1 | `unknown` |
| `Tag` | `@nexconn/chat` | `class/type/enum` | 2 | `auto, requires-auth, unknown` |
| `Tag.createTag` | `@nexconn/chat` | `method` | 2 | `auto` |
| `Tag.createTaggedChannelsQuery` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `Tag.getTags` | `@nexconn/chat` | `method` | 2 | `requires-auth, unknown` |
| `TagHandler` | `@nexconn/chat` | `class/type/enum` | 2 | `manual, requires-auth` |
| `TextMessageContent` | `@nexconn/chat` | `class/type/enum` | 7 | `auto, manual, requires-auth, unknown` |
| `Timestamp` | `@nexconn/chat` | `class/type/enum` | 1 | `requires-auth` |
| `TranslateHandler` | `@nexconn/chat` | `class/type/enum` | 2 | `manual, requires-auth` |
| `TranslateMessageParam` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `Use` | `@nexconn/chat` | `class/type/enum` | 1 | `manual` |
| `UserHandler` | `@nexconn/chat` | `class/type/enum` | 3 | `manual, requires-auth` |
| `UserSettingsHandler` | `@nexconn/chat` | `class/type/enum` | 1 | `manual, requires-auth` |
| `channel.addAdmins` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `channel.clearDraft` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `channel.clearUnreadCount` | `@nexconn/chat` | `method` | 3 | `manual, unknown` |
| `channel.delete` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `channel.deleteMessageForAll` | `@nexconn/chat` | `method` | 4 | `auto` |
| `channel.deleteMessagesForMe` | `@nexconn/chat` | `method` | 2 | `auto` |
| `channel.deleteMessagesForMeByTimestamp` | `@nexconn/chat` | `method` | 2 | `unknown` |
| `channel.deleteMetadata` | `@nexconn/chat` | `method` | 1 | `manual` |
| `channel.dismiss` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `channel.enterChannel` | `@nexconn/chat` | `method` | 3 | `requires-auth` |
| `channel.exitChannel` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `channel.getMembers` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `channel.getMetadata` | `@nexconn/chat` | `method` | 1 | `manual` |
| `channel.join` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `channel.kickMembers` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `channel.leave` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `channel.pin` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `channel.reload` | `@nexconn/chat` | `method` | 2 | `manual, unknown` |
| `channel.removeAdmins` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `channel.saveDraft` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `channel.sendMediaMessage` | `@nexconn/chat` | `method` | 3 | `requires-auth` |
| `channel.sendMessage` | `@nexconn/chat` | `method` | 11 | `requires-auth` |
| `channel.sendReadReceiptResponse` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `channel.sendTypingStatus` | `@nexconn/chat` | `method` | 1 | `manual` |
| `channel.setMemberInfo` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `channel.setMetadata` | `@nexconn/chat` | `method` | 1 | `manual` |
| `channel.setNoDisturbLevel` | `@nexconn/chat` | `method` | 2 | `auto, unknown` |
| `channel.transferOwner` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `channel.unpin` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `community.getSubChannels` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `community.getUnreadCount` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `community.setNoDisturbLevel` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `event.events.forEach` | `@nexconn/chat` | `method` | 1 | `manual` |
| `events.forEach` | `@nexconn/chat` | `method` | 1 | `manual` |
| `groupChannel.sendMessage` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `message.deleteMetadata` | `@nexconn/chat` | `method` | 2 | `unknown` |
| `message.setMetadata` | `@nexconn/chat` | `method` | 2 | `requires-auth, unknown` |
| `messages.forEach` | `@nexconn/chat` | `method` | 9 | `manual, requires-auth` |
| `onChannelDestroyed` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onCommunityChannelsSyncCompleted` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onCommunitySubChannelDeleted` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onCommunitySubChannelTypeChanged` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onCommunitySubChannelUserKicked` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onConnectionStatusChanged` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onEnterFailed` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onEntered` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onExited` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onMetadataChanged` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onMetadataSynced` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onNotifyMultiLoginSync` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onParticipantBanned` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onParticipantChanged` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onParticipantMuted` | `@nexconn/chat` | `event-callback` | 1 | `requires-auth` |
| `onStreamMessageRequestComplete` | `@nexconn/chat` | `event-callback` | 1 | `unknown` |
| `openChannel.sendMessage` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `query.loadNextPage` | `@nexconn/chat` | `method` | 22 | `auto, manual, requires-auth, unknown` |
| `sentMessage.deleteMetadata` | `@nexconn/chat` | `method` | 2 | `requires-auth, unknown` |
| `sentMessage.setMetadata` | `@nexconn/chat` | `method` | 2 | `requires-auth` |
| `subChannel.sendMessage` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `tag.addChannels` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `tag.delete` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `tag.deleteChannels` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `tag.getUnreadCount` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `tag.update` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `translateModule.setAutoTranslateEnabled` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `translateModule.setTranslationLanguage` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `translateModule.translateMessages` | `@nexconn/chat` | `method` | 1 | `manual` |
| `userModule.acceptFriendApplication` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `userModule.addFriend` | `@nexconn/chat` | `method` | 1 | `requires-auth` |
| `userModule.getFriendsInfo` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `userModule.getMyUserProfile` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `userModule.getUserProfiles` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `userModule.refuseFriendApplication` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `userModule.removeFriends` | `@nexconn/chat` | `method` | 1 | `unknown` |
| `userModule.subscribeEvent` | `@nexconn/chat` | `method` | 1 | `manual` |
| `userModule.unsubscribeEvent` | `@nexconn/chat` | `method` | 1 | `manual` |
| `userModule.updateMyUserProfile` | `@nexconn/chat` | `method` | 1 | `unknown` |

## builtin-translation

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / Translate messages
- Browser UAT: `manual`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `list` | `TranslateMessageParam[]` | Yes | Array of translation request descriptors (max 10 items) |
| `force` | `boolean` | No | Re-translate messages that already have a translation. Default: `false`. |
| `mode` | `TranslateMode` | No | Translation mode. Default: `TranslateMode.MECHANICAL`. |

Example excerpt:

```ts
import { NCEngine, TextMessageContent, TranslateMessageParam } from '@nexconn/chat';

// Create a translation request for an existing message
const param = new TranslateMessageParam(
  message.messageId,    // messageUId: stable message identifier
  'auto',               // sourceLanguage: 'auto' to detect automatically
  'en',                 // targetLanguage: override user default (optional)
  (message.content as TextMessageContent).text, // text: original text on Web
);

const { code } = await NCEngine.translateModule.translateMessages({
  list: [param],
  force: false, // Re-translate even if already translated
});
if (code === 0) {
  console.log('Translation request submitted');
} else {
  console.log('Translation failed. Code:', code);
}
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / Listen for translation events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: See [Supported languages and codes](./supported-languages-and-codes.md) for the full list of supported language codes.

Example excerpt:

```ts
import { NCEngine, TranslateHandler } from '@nexconn/chat';

NCEngine.addTranslateHandler('trans-handler', new TranslateHandler({
  onTranslationCompleted({ results }) {
    console.log('Translation finished:', results);
  },
  onAutoTranslateStateChanged({ isEnabled }) {
    console.log('Auto-translate state changed:', isEnabled);
  },
  onTranslationLanguageChanged({ language }) {
    console.log('Translation language changed to:', language);
  },
}));
```

### `NCEngine.addTranslateHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / Listen for translation events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: See [Supported languages and codes](./supported-languages-and-codes.md) for the full list of supported language codes.

Example excerpt:

```ts
import { NCEngine, TranslateHandler } from '@nexconn/chat';

NCEngine.addTranslateHandler('trans-handler', new TranslateHandler({
  onTranslationCompleted({ results }) {
    console.log('Translation finished:', results);
  },
  onAutoTranslateStateChanged({ isEnabled }) {
    console.log('Auto-translate state changed:', isEnabled);
  },
  onTranslationLanguageChanged({ language }) {
    console.log('Translation language changed to:', language);
  },
}));
```

### `NCEngine.translateModule`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / How it works
- Browser UAT: `unknown`
- Confidence: `low`
- Summary: The translation service processes text messages on the server and returns the translated content. Access translation capabilities through `NCEngine.translateModule`.

### `NCEngine.translateModule.setAutoTranslateEnabled`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / Enable auto-translate
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.translateModule.setAutoTranslateEnabled(true);
if (code === 0) {
  console.log('Auto-translate enabled');
}
```

### `NCEngine.translateModule.setTranslationLanguage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / Set translation language
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.translateModule.setTranslationLanguage('en');
if (code === 0) {
  console.log('Translation language set to English');
}
```

### `NCEngine.translateModule.translateMessages`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / Translate messages
- Browser UAT: `manual`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `list` | `TranslateMessageParam[]` | Yes | Array of translation request descriptors (max 10 items) |
| `force` | `boolean` | No | Re-translate messages that already have a translation. Default: `false`. |
| `mode` | `TranslateMode` | No | Translation mode. Default: `TranslateMode.MECHANICAL`. |

Example excerpt:

```ts
import { NCEngine, TextMessageContent, TranslateMessageParam } from '@nexconn/chat';

// Create a translation request for an existing message
const param = new TranslateMessageParam(
  message.messageId,    // messageUId: stable message identifier
  'auto',               // sourceLanguage: 'auto' to detect automatically
  'en',                 // targetLanguage: override user default (optional)
  (message.content as TextMessageContent).text, // text: original text on Web
);

const { code } = await NCEngine.translateModule.translateMessages({
  list: [param],
  force: false, // Re-translate even if already translated
});
if (code === 0) {
  console.log('Translation request submitted');
} else {
  console.log('Translation failed. Code:', code);
}
```

### `TextMessageContent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / Translate messages
- Browser UAT: `manual`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `list` | `TranslateMessageParam[]` | Yes | Array of translation request descriptors (max 10 items) |
| `force` | `boolean` | No | Re-translate messages that already have a translation. Default: `false`. |
| `mode` | `TranslateMode` | No | Translation mode. Default: `TranslateMode.MECHANICAL`. |

Example excerpt:

```ts
import { NCEngine, TextMessageContent, TranslateMessageParam } from '@nexconn/chat';

// Create a translation request for an existing message
const param = new TranslateMessageParam(
  message.messageId,    // messageUId: stable message identifier
  'auto',               // sourceLanguage: 'auto' to detect automatically
  'en',                 // targetLanguage: override user default (optional)
  (message.content as TextMessageContent).text, // text: original text on Web
);

const { code } = await NCEngine.translateModule.translateMessages({
  list: [param],
  force: false, // Re-translate even if already translated
});
if (code === 0) {
  console.log('Translation request submitted');
} else {
  console.log('Translation failed. Code:', code);
}
```

### `TranslateHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / Listen for translation events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: See [Supported languages and codes](./supported-languages-and-codes.md) for the full list of supported language codes.

Example excerpt:

```ts
import { NCEngine, TranslateHandler } from '@nexconn/chat';

NCEngine.addTranslateHandler('trans-handler', new TranslateHandler({
  onTranslationCompleted({ results }) {
    console.log('Translation finished:', results);
  },
  onAutoTranslateStateChanged({ isEnabled }) {
    console.log('Auto-translate state changed:', isEnabled);
  },
  onTranslationLanguageChanged({ language }) {
    console.log('Translation language changed to:', language);
  },
}));
```

### `TranslateMessageParam`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / Translate messages
- Browser UAT: `manual`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `list` | `TranslateMessageParam[]` | Yes | Array of translation request descriptors (max 10 items) |
| `force` | `boolean` | No | Re-translate messages that already have a translation. Default: `false`. |
| `mode` | `TranslateMode` | No | Translation mode. Default: `TranslateMode.MECHANICAL`. |

Example excerpt:

```ts
import { NCEngine, TextMessageContent, TranslateMessageParam } from '@nexconn/chat';

// Create a translation request for an existing message
const param = new TranslateMessageParam(
  message.messageId,    // messageUId: stable message identifier
  'auto',               // sourceLanguage: 'auto' to detect automatically
  'en',                 // targetLanguage: override user default (optional)
  (message.content as TextMessageContent).text, // text: original text on Web
);

const { code } = await NCEngine.translateModule.translateMessages({
  list: [param],
  force: false, // Re-translate even if already translated
});
if (code === 0) {
  console.log('Translation request submitted');
} else {
  console.log('Translation failed. Code:', code);
}
```

### `translateModule.setAutoTranslateEnabled`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / Enable auto-translate
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.translateModule.setAutoTranslateEnabled(true);
if (code === 0) {
  console.log('Auto-translate enabled');
}
```

### `translateModule.setTranslationLanguage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / Set translation language
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.translateModule.setTranslationLanguage('en');
if (code === 0) {
  console.log('Translation language set to English');
}
```

### `translateModule.translateMessages`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `builtin-translation/overview.md`
- Document / heading: Built-in translation / Translate messages
- Browser UAT: `manual`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `list` | `TranslateMessageParam[]` | Yes | Array of translation request descriptors (max 10 items) |
| `force` | `boolean` | No | Re-translate messages that already have a translation. Default: `false`. |
| `mode` | `TranslateMode` | No | Translation mode. Default: `TranslateMode.MECHANICAL`. |

Example excerpt:

```ts
import { NCEngine, TextMessageContent, TranslateMessageParam } from '@nexconn/chat';

// Create a translation request for an existing message
const param = new TranslateMessageParam(
  message.messageId,    // messageUId: stable message identifier
  'auto',               // sourceLanguage: 'auto' to detect automatically
  'en',                 // targetLanguage: override user default (optional)
  (message.content as TextMessageContent).text, // text: original text on Web
);

const { code } = await NCEngine.translateModule.translateMessages({
  list: [param],
  force: false, // Re-translate even if already translated
});
if (code === 0) {
  console.log('Translation request submitted');
} else {
  console.log('Translation failed. Code:', code);
}
```

## channel

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Add channels to a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag, DirectChannel } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: addCode } = await tag.addChannels([
    new DirectChannel('user1').identifier,
  ]);
  if (addCode === 0) {
    console.log('Channels added to tag');
  }
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Remove channels from a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag, DirectChannel } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: removeCode } = await tag.deleteChannels([
    new DirectChannel('user1').identifier,
  ]);
  if (removeCode === 0) {
    console.log('Channels removed from tag');
  }
}
```

### `Tag`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Create a tag
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tag } = await Tag.createTag({
  tagId: 'work',
  tagName: 'Work',
});
if (code === 0) {
  console.log('Tag created:', tag);
}
```

### `Tag`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Get all tags
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0) {
  console.log('Tags:', tags);
}
```

### `Tag`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Add channels to a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag, DirectChannel } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: addCode } = await tag.addChannels([
    new DirectChannel('user1').identifier,
  ]);
  if (addCode === 0) {
    console.log('Channels added to tag');
  }
}
```

### `Tag`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Remove channels from a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag, DirectChannel } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: removeCode } = await tag.deleteChannels([
    new DirectChannel('user1').identifier,
  ]);
  if (removeCode === 0) {
    console.log('Channels removed from tag');
  }
}
```

### `Tag`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Get channels in a tag
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use a query to retrieve channels associated with a tag:

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const query = Tag.createTaggedChannelsQuery({
    tagId: tag.tagId,
    pageSize: 20,
  });
  const { code: queryCode, data: channels } = await query.loadNextPage();
  if (queryCode === 0) {
    console.log('Channels in tag:', channels);
  }
}
```

### `Tag.createTag`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Create a tag
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tag } = await Tag.createTag({
  tagId: 'work',
  tagName: 'Work',
});
if (code === 0) {
  console.log('Tag created:', tag);
}
```

### `Tag.createTaggedChannelsQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Get channels in a tag
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use a query to retrieve channels associated with a tag:

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const query = Tag.createTaggedChannelsQuery({
    tagId: tag.tagId,
    pageSize: 20,
  });
  const { code: queryCode, data: channels } = await query.loadNextPage();
  if (queryCode === 0) {
    console.log('Channels in tag:', channels);
  }
}
```

### `Tag.getTags`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Get all tags
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0) {
  console.log('Tags:', tags);
}
```

### `Tag.getTags`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Add channels to a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag, DirectChannel } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: addCode } = await tag.addChannels([
    new DirectChannel('user1').identifier,
  ]);
  if (addCode === 0) {
    console.log('Channels added to tag');
  }
}
```

### `Tag.getTags`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Remove channels from a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag, DirectChannel } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: removeCode } = await tag.deleteChannels([
    new DirectChannel('user1').identifier,
  ]);
  if (removeCode === 0) {
    console.log('Channels removed from tag');
  }
}
```

### `Tag.getTags`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Get channels in a tag
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use a query to retrieve channels associated with a tag:

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const query = Tag.createTaggedChannelsQuery({
    tagId: tag.tagId,
    pageSize: 20,
  });
  const { code: queryCode, data: channels } = await query.loadNextPage();
  if (queryCode === 0) {
    console.log('Channels in tag:', channels);
  }
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Get channels in a tag
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use a query to retrieve channels associated with a tag:

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const query = Tag.createTaggedChannelsQuery({
    tagId: tag.tagId,
    pageSize: 20,
  });
  const { code: queryCode, data: channels } = await query.loadNextPage();
  if (queryCode === 0) {
    console.log('Channels in tag:', channels);
  }
}
```

### `tag.addChannels`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Add channels to a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag, DirectChannel } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: addCode } = await tag.addChannels([
    new DirectChannel('user1').identifier,
  ]);
  if (addCode === 0) {
    console.log('Channels added to tag');
  }
}
```

### `tag.deleteChannels`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/conversationTag.md`
- Document / heading: Channel tags overview / Remove channels from a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag, DirectChannel } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: removeCode } = await tag.deleteChannels([
    new DirectChannel('user1').identifier,
  ]);
  if (removeCode === 0) {
    console.log('Channels removed from tag');
  }
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/delete.md`
- Document / heading: Delete a channel / Delete multiple channels
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Use `BaseChannel.deleteChannels` with an array of channel identifiers:

Example excerpt:

```ts
import { BaseChannel, DirectChannel, GroupChannel } from '@nexconn/chat';

const { code } = await BaseChannel.deleteChannels([
  new DirectChannel('user1').identifier,
  new GroupChannel('group1').identifier,
]);
if (code === 0) {
  console.log('Channels deleted');
}
```

### `BaseChannel.deleteChannels`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/delete.md`
- Document / heading: Delete a channel / Delete multiple channels
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Use `BaseChannel.deleteChannels` with an array of channel identifiers:

Example excerpt:

```ts
import { BaseChannel, DirectChannel, GroupChannel } from '@nexconn/chat';

const { code } = await BaseChannel.deleteChannels([
  new DirectChannel('user1').identifier,
  new GroupChannel('group1').identifier,
]);
if (code === 0) {
  console.log('Channels deleted');
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/delete.md`
- Document / heading: Delete a channel / Delete a single channel
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Call `channel.delete()` on a channel instance:

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.delete();
if (code === 0) {
  console.log('Channel deleted');
} else {
  console.log('Delete failed. Code:', code);
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/delete.md`
- Document / heading: Delete a channel / Delete multiple channels
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Use `BaseChannel.deleteChannels` with an array of channel identifiers:

Example excerpt:

```ts
import { BaseChannel, DirectChannel, GroupChannel } from '@nexconn/chat';

const { code } = await BaseChannel.deleteChannels([
  new DirectChannel('user1').identifier,
  new GroupChannel('group1').identifier,
]);
if (code === 0) {
  console.log('Channels deleted');
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/delete.md`
- Document / heading: Delete a channel / Delete multiple channels
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Use `BaseChannel.deleteChannels` with an array of channel identifiers:

Example excerpt:

```ts
import { BaseChannel, DirectChannel, GroupChannel } from '@nexconn/chat';

const { code } = await BaseChannel.deleteChannels([
  new DirectChannel('user1').identifier,
  new GroupChannel('group1').identifier,
]);
if (code === 0) {
  console.log('Channels deleted');
}
```

### `channel.delete`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/delete.md`
- Document / heading: Delete a channel / Delete a single channel
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Call `channel.delete()` on a channel instance:

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.delete();
if (code === 0) {
  console.log('Channel deleted');
} else {
  console.log('Delete failed. Code:', code);
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/do-not-disturb-by-target-id.md`
- Document / heading: Set channel DND / Get the DND setting for a channel
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The current DND level is available as the `noDisturbLevel` property on the channel object (populated after the channel list is fetched):

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { data: channels } = await query.loadNextPage();

const channel = channels?.find(ch => ch.channelId === '<target-user-id>') as DirectChannel | undefined;
if (channel) {
  console.log('Current DND level:', channel.noDisturbLevel);
}
```

### `BaseChannel.createChannelsQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/do-not-disturb-by-target-id.md`
- Document / heading: Set channel DND / Get the DND setting for a channel
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The current DND level is available as the `noDisturbLevel` property on the channel object (populated after the channel list is fetched):

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { data: channels } = await query.loadNextPage();

const channel = channels?.find(ch => ch.channelId === '<target-user-id>') as DirectChannel | undefined;
if (channel) {
  console.log('Current DND level:', channel.noDisturbLevel);
}
```

### `ChannelNoDisturbLevel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/do-not-disturb-by-target-id.md`
- Document / heading: Set channel DND / Set DND for a channel
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { DirectChannel, ChannelNoDisturbLevel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.setNoDisturbLevel(ChannelNoDisturbLevel.MUTED);
if (code === 0) {
  console.log('DND set successfully');
}
```

### `ChannelNoDisturbLevel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/do-not-disturb-by-target-id.md`
- Document / heading: Set channel DND / Remove DND for a channel
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Reset to the default level:

Example excerpt:

```ts
import { DirectChannel, ChannelNoDisturbLevel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.setNoDisturbLevel(ChannelNoDisturbLevel.DEFAULT);
if (code === 0) {
  console.log('DND removed');
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/do-not-disturb-by-target-id.md`
- Document / heading: Set channel DND / Set DND for a channel
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { DirectChannel, ChannelNoDisturbLevel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.setNoDisturbLevel(ChannelNoDisturbLevel.MUTED);
if (code === 0) {
  console.log('DND set successfully');
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/do-not-disturb-by-target-id.md`
- Document / heading: Set channel DND / Get the DND setting for a channel
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The current DND level is available as the `noDisturbLevel` property on the channel object (populated after the channel list is fetched):

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { data: channels } = await query.loadNextPage();

const channel = channels?.find(ch => ch.channelId === '<target-user-id>') as DirectChannel | undefined;
if (channel) {
  console.log('Current DND level:', channel.noDisturbLevel);
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/do-not-disturb-by-target-id.md`
- Document / heading: Set channel DND / Remove DND for a channel
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Reset to the default level:

Example excerpt:

```ts
import { DirectChannel, ChannelNoDisturbLevel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.setNoDisturbLevel(ChannelNoDisturbLevel.DEFAULT);
if (code === 0) {
  console.log('DND removed');
}
```

### `channel.setNoDisturbLevel`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/do-not-disturb-by-target-id.md`
- Document / heading: Set channel DND / Set DND for a channel
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { DirectChannel, ChannelNoDisturbLevel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.setNoDisturbLevel(ChannelNoDisturbLevel.MUTED);
if (code === 0) {
  console.log('DND set successfully');
}
```

### `channel.setNoDisturbLevel`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/do-not-disturb-by-target-id.md`
- Document / heading: Set channel DND / Remove DND for a channel
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Reset to the default level:

Example excerpt:

```ts
import { DirectChannel, ChannelNoDisturbLevel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.setNoDisturbLevel(ChannelNoDisturbLevel.DEFAULT);
if (code === 0) {
  console.log('DND removed');
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/do-not-disturb-by-target-id.md`
- Document / heading: Set channel DND / Get the DND setting for a channel
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The current DND level is available as the `noDisturbLevel` property on the channel object (populated after the channel list is fetched):

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { data: channels } = await query.loadNextPage();

const channel = channels?.find(ch => ch.channelId === '<target-user-id>') as DirectChannel | undefined;
if (channel) {
  console.log('Current DND level:', channel.noDisturbLevel);
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/draft.md`
- Document / heading: Manage drafts / Get a channel's draft
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The draft is stored on the `BaseChannel` instance. After fetching the channel list, access the draft through the `draft` property:

Example excerpt:

```ts
import { BaseChannel, DirectChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channels } = await query.loadNextPage();
if (code === 0 && channels) {
  for (const ch of channels) {
    if (ch.draft) {
      console.log('Channel has draft:', ch.identifier, ch.draft);
    }
  }
}
```

### `BaseChannel.createChannelsQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/draft.md`
- Document / heading: Manage drafts / Get a channel's draft
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The draft is stored on the `BaseChannel` instance. After fetching the channel list, access the draft through the `draft` property:

Example excerpt:

```ts
import { BaseChannel, DirectChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channels } = await query.loadNextPage();
if (code === 0 && channels) {
  for (const ch of channels) {
    if (ch.draft) {
      console.log('Channel has draft:', ch.identifier, ch.draft);
    }
  }
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/draft.md`
- Document / heading: Manage drafts / Save a draft
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Call `channel.saveDraft` with the draft content string:

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.saveDraft('This is a draft message');
if (code === 0) {
  console.log('Draft saved');
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/draft.md`
- Document / heading: Manage drafts / Clear a draft
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.clearDraft();
if (code === 0) {
  console.log('Draft cleared');
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/draft.md`
- Document / heading: Manage drafts / Get a channel's draft
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The draft is stored on the `BaseChannel` instance. After fetching the channel list, access the draft through the `draft` property:

Example excerpt:

```ts
import { BaseChannel, DirectChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channels } = await query.loadNextPage();
if (code === 0 && channels) {
  for (const ch of channels) {
    if (ch.draft) {
      console.log('Channel has draft:', ch.identifier, ch.draft);
    }
  }
}
```

### `channel.clearDraft`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/draft.md`
- Document / heading: Manage drafts / Clear a draft
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.clearDraft();
if (code === 0) {
  console.log('Draft cleared');
}
```

### `channel.saveDraft`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/draft.md`
- Document / heading: Manage drafts / Save a draft
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Call `channel.saveDraft` with the draft content string:

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.saveDraft('This is a draft message');
if (code === 0) {
  console.log('Draft saved');
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/draft.md`
- Document / heading: Manage drafts / Get a channel's draft
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The draft is stored on the `BaseChannel` instance. After fetching the channel list, access the draft through the `draft` property:

Example excerpt:

```ts
import { BaseChannel, DirectChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channels } = await query.loadNextPage();
if (code === 0 && channels) {
  for (const ch of channels) {
    if (ch.draft) {
      console.log('Channel has draft:', ch.identifier, ch.draft);
    }
  }
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/get-list.md`
- Document / heading: Get channels / Get the channel list
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use `BaseChannel.createChannelsQuery` to fetch the channel list with pagination support.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `pageSize` | `number` | No | Number of channels per page. Default: `20`. |
| `startTime` | `number` | No | Timestamp to start from for pagination. |

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channelList } = await query.loadNextPage();
if (code === 0) {
  console.log('Channel list:', channelList);
} else {
  console.log('Failed to get channels. Code:', code);
}
```

### `BaseChannel.createChannelsQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/get-list.md`
- Document / heading: Get channels / Get the channel list
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use `BaseChannel.createChannelsQuery` to fetch the channel list with pagination support.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `pageSize` | `number` | No | Number of channels per page. Default: `20`. |
| `startTime` | `number` | No | Timestamp to start from for pagination. |

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channelList } = await query.loadNextPage();
if (code === 0) {
  console.log('Channel list:', channelList);
} else {
  console.log('Failed to get channels. Code:', code);
}
```

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/get-list.md`
- Document / heading: Get channels / Listen for channel updates
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a channel handler to receive real-time notifications when channel pin or DND status changes:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('my-handler', new ChannelHandler({
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin changed:', channelIdentifier, isPinned);
  },
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('Channel DND changed:', channelIdentifier, level);
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/get-list.md`
- Document / heading: Get channels / Listen for channel updates
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a channel handler to receive real-time notifications when channel pin or DND status changes:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('my-handler', new ChannelHandler({
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin changed:', channelIdentifier, isPinned);
  },
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('Channel DND changed:', channelIdentifier, level);
  },
}));
```

### `NCEngine.addChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/get-list.md`
- Document / heading: Get channels / Listen for channel updates
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a channel handler to receive real-time notifications when channel pin or DND status changes:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('my-handler', new ChannelHandler({
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin changed:', channelIdentifier, isPinned);
  },
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('Channel DND changed:', channelIdentifier, level);
  },
}));
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/get-list.md`
- Document / heading: Get channels / Get the channel list
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use `BaseChannel.createChannelsQuery` to fetch the channel list with pagination support.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `pageSize` | `number` | No | Number of channels per page. Default: `20`. |
| `startTime` | `number` | No | Timestamp to start from for pagination. |

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channelList } = await query.loadNextPage();
if (code === 0) {
  console.log('Channel list:', channelList);
} else {
  console.log('Failed to get channels. Code:', code);
}
```

### `ChannelType`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/intro.md`
- Document / heading: Channel overview / Channel properties
- Browser UAT: `unknown`
- Confidence: `low`
- Summary: Each channel object contains the following key properties:

### `CommunityChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/intro.md`
- Document / heading: Channel overview / Channel types
- Browser UAT: `requires-auth`
- Confidence: `low`

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/intro.md`
- Document / heading: Channel overview / Channel types
- Browser UAT: `requires-auth`
- Confidence: `low`

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/intro.md`
- Document / heading: Channel overview / Channel types
- Browser UAT: `requires-auth`
- Confidence: `low`

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/intro.md`
- Document / heading: Channel overview / Channel types
- Browser UAT: `requires-auth`
- Confidence: `low`

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/intro.md`
- Document / heading: Channel overview / Channel types
- Browser UAT: `requires-auth`
- Confidence: `low`

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Listen for tag changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `TagHandler` to receive real-time tag update notifications:

Example excerpt:

```ts
import { NCEngine, TagHandler } from '@nexconn/chat';

NCEngine.addTagHandler('my-tag-handler', new TagHandler({
  onTagChanged(): void {
    console.log('Tags changed');
  },
  onChannelTagChanged(): void {
    console.log('Tag channels changed');
  },
}));

// Remove when no longer needed
NCEngine.removeTagHandler('my-tag-handler');
```

### `NCEngine.addTagHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Listen for tag changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `TagHandler` to receive real-time tag update notifications:

Example excerpt:

```ts
import { NCEngine, TagHandler } from '@nexconn/chat';

NCEngine.addTagHandler('my-tag-handler', new TagHandler({
  onTagChanged(): void {
    console.log('Tags changed');
  },
  onChannelTagChanged(): void {
    console.log('Tag channels changed');
  },
}));

// Remove when no longer needed
NCEngine.removeTagHandler('my-tag-handler');
```

### `NCEngine.removeTagHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Listen for tag changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `TagHandler` to receive real-time tag update notifications:

Example excerpt:

```ts
import { NCEngine, TagHandler } from '@nexconn/chat';

NCEngine.addTagHandler('my-tag-handler', new TagHandler({
  onTagChanged(): void {
    console.log('Tags changed');
  },
  onChannelTagChanged(): void {
    console.log('Tag channels changed');
  },
}));

// Remove when no longer needed
NCEngine.removeTagHandler('my-tag-handler');
```

### `Tag`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Create a tag
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tag } = await Tag.createTag({
  tagId: 'work',
  tagName: 'Work',
});
if (code === 0) {
  console.log('Tag created:', tag);
}
```

### `Tag`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Update a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: updateCode } = await tag.update('Updated Name');
  if (updateCode === 0) {
    console.log('Tag updated');
  }
}
```

### `Tag`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Delete a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: deleteCode } = await tag.delete();
  if (deleteCode === 0) {
    console.log('Tag deleted');
  }
}
```

### `Tag`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Get unread count by tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: unreadCode, data: unreadCount } = await tag.getUnreadCount(false); // false: exclude muted channels
  if (unreadCode === 0) {
    console.log('Unread count in tag:', unreadCount);
  }
}
```

### `Tag.createTag`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Create a tag
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tag } = await Tag.createTag({
  tagId: 'work',
  tagName: 'Work',
});
if (code === 0) {
  console.log('Tag created:', tag);
}
```

### `Tag.getTags`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Update a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: updateCode } = await tag.update('Updated Name');
  if (updateCode === 0) {
    console.log('Tag updated');
  }
}
```

### `Tag.getTags`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Delete a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: deleteCode } = await tag.delete();
  if (deleteCode === 0) {
    console.log('Tag deleted');
  }
}
```

### `Tag.getTags`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Get unread count by tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: unreadCode, data: unreadCount } = await tag.getUnreadCount(false); // false: exclude muted channels
  if (unreadCode === 0) {
    console.log('Unread count in tag:', unreadCount);
  }
}
```

### `TagHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Listen for tag changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `TagHandler` to receive real-time tag update notifications:

Example excerpt:

```ts
import { NCEngine, TagHandler } from '@nexconn/chat';

NCEngine.addTagHandler('my-tag-handler', new TagHandler({
  onTagChanged(): void {
    console.log('Tags changed');
  },
  onChannelTagChanged(): void {
    console.log('Tag channels changed');
  },
}));

// Remove when no longer needed
NCEngine.removeTagHandler('my-tag-handler');
```

### `tag.delete`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Delete a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: deleteCode } = await tag.delete();
  if (deleteCode === 0) {
    console.log('Tag deleted');
  }
}
```

### `tag.getUnreadCount`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Get unread count by tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: unreadCode, data: unreadCount } = await tag.getUnreadCount(false); // false: exclude muted channels
  if (unreadCode === 0) {
    console.log('Unread count in tag:', unreadCount);
  }
}
```

### `tag.update`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/manage-conversation-tags.md`
- Document / heading: Manage tag data / Update a tag
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { Tag } from '@nexconn/chat';

const { code, data: tags } = await Tag.getTags();
if (code === 0 && tags && tags.length > 0) {
  const tag = tags[0];
  const { code: updateCode } = await tag.update('Updated Name');
  if (updateCode === 0) {
    console.log('Tag updated');
  }
}
```

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/share-conversation-status-between-clients.md`
- Document / heading: Multi-device channel status sync / How it works
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: When a user pins a channel or changes DND settings on one device, all other connected devices receive real-time sync notifications through the `ChannelHandler`.

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/share-conversation-status-between-clients.md`
- Document / heading: Multi-device channel status sync / Listen for sync events
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('sync-handler', new ChannelHandler({
  // Called when a channel's pin status changes
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Pin synced:', channelIdentifier, 'pinned:', isPinned);
    // Update your channel list UI accordingly
  },

  // Called when a channel's DND level changes
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('DND synced:', channelIdentifier, 'level:', level);
    // Update your DND settings UI accordingly
  },
}));
```

### `ChannelNoDisturbLevel.ALL_MESSAGE`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/share-conversation-status-between-clients.md`
- Document / heading: Multi-device channel status sync / ChannelNoDisturbLevel` values
- Browser UAT: `manual`
- Confidence: `low`

### `ChannelNoDisturbLevel.DEFAULT`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/share-conversation-status-between-clients.md`
- Document / heading: Multi-device channel status sync / ChannelNoDisturbLevel` values
- Browser UAT: `manual`
- Confidence: `low`

### `ChannelNoDisturbLevel.MENTION`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/share-conversation-status-between-clients.md`
- Document / heading: Multi-device channel status sync / ChannelNoDisturbLevel` values
- Browser UAT: `manual`
- Confidence: `low`

### `ChannelNoDisturbLevel.MENTION_ALL`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/share-conversation-status-between-clients.md`
- Document / heading: Multi-device channel status sync / ChannelNoDisturbLevel` values
- Browser UAT: `manual`
- Confidence: `low`

### `ChannelNoDisturbLevel.MENTION_USERS`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/share-conversation-status-between-clients.md`
- Document / heading: Multi-device channel status sync / ChannelNoDisturbLevel` values
- Browser UAT: `manual`
- Confidence: `low`

### `ChannelNoDisturbLevel.MUTED`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/share-conversation-status-between-clients.md`
- Document / heading: Multi-device channel status sync / ChannelNoDisturbLevel` values
- Browser UAT: `manual`
- Confidence: `low`

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/share-conversation-status-between-clients.md`
- Document / heading: Multi-device channel status sync / Listen for sync events
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('sync-handler', new ChannelHandler({
  // Called when a channel's pin status changes
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Pin synced:', channelIdentifier, 'pinned:', isPinned);
    // Update your channel list UI accordingly
  },

  // Called when a channel's DND level changes
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('DND synced:', channelIdentifier, 'level:', level);
    // Update your DND settings UI accordingly
  },
}));
```

### `NCEngine.addChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/share-conversation-status-between-clients.md`
- Document / heading: Multi-device channel status sync / Listen for sync events
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('sync-handler', new ChannelHandler({
  // Called when a channel's pin status changes
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Pin synced:', channelIdentifier, 'pinned:', isPinned);
    // Update your channel list UI accordingly
  },

  // Called when a channel's DND level changes
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('DND synced:', channelIdentifier, 'level:', level);
    // Update your DND settings UI accordingly
  },
}));
```

### `NCEngine.removeChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/share-conversation-status-between-clients.md`
- Document / heading: Multi-device channel status sync / Remove the handler
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
NCEngine.removeChannelHandler('sync-handler');
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/stick-to-top.md`
- Document / heading: Pin a channel / Listen for pin status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: When a channel is pinned or unpinned on another device, the `ChannelHandler` callback fires to keep all clients in sync:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('pin-handler', new ChannelHandler({
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin status changed:', channelIdentifier, 'pinned:', isPinned);
  },
}));
```

### `BaseChannel.getPinnedChannels`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/stick-to-top.md`
- Document / heading: Pin a channel / Listen for pin status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: When a channel is pinned or unpinned on another device, the `ChannelHandler` callback fires to keep all clients in sync:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('pin-handler', new ChannelHandler({
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin status changed:', channelIdentifier, 'pinned:', isPinned);
  },
}));
```

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/stick-to-top.md`
- Document / heading: Pin a channel / Listen for pin status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: When a channel is pinned or unpinned on another device, the `ChannelHandler` callback fires to keep all clients in sync:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('pin-handler', new ChannelHandler({
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin status changed:', channelIdentifier, 'pinned:', isPinned);
  },
}));
```

### `ChannelType`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/stick-to-top.md`
- Document / heading: Pin a channel / Listen for pin status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: When a channel is pinned or unpinned on another device, the `ChannelHandler` callback fires to keep all clients in sync:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('pin-handler', new ChannelHandler({
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin status changed:', channelIdentifier, 'pinned:', isPinned);
  },
}));
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/stick-to-top.md`
- Document / heading: Pin a channel / Pin a channel
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.pin();
if (code === 0) {
  console.log('Channel pinned');
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/stick-to-top.md`
- Document / heading: Pin a channel / Unpin a channel
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.unpin();
if (code === 0) {
  console.log('Channel unpinned');
}
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/stick-to-top.md`
- Document / heading: Pin a channel / Listen for pin status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: When a channel is pinned or unpinned on another device, the `ChannelHandler` callback fires to keep all clients in sync:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('pin-handler', new ChannelHandler({
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin status changed:', channelIdentifier, 'pinned:', isPinned);
  },
}));
```

### `NCEngine.addChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/stick-to-top.md`
- Document / heading: Pin a channel / Listen for pin status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: When a channel is pinned or unpinned on another device, the `ChannelHandler` callback fires to keep all clients in sync:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('pin-handler', new ChannelHandler({
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin status changed:', channelIdentifier, 'pinned:', isPinned);
  },
}));
```

### `channel.pin`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/stick-to-top.md`
- Document / heading: Pin a channel / Pin a channel
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.pin();
if (code === 0) {
  console.log('Channel pinned');
}
```

### `channel.unpin`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/stick-to-top.md`
- Document / heading: Pin a channel / Unpin a channel
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.unpin();
if (code === 0) {
  console.log('Channel unpinned');
}
```

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/syncReadStatus.md`
- Document / heading: Sync read status across devices / Listen for read status sync events
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When another device clears the unread count for a channel, your current device receives a notification:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('sync-handler', new ChannelHandler({
  onChannelStatusSyncCompleted({ code }) {
    // Called when channel status data (including read status) finishes syncing
    console.log('Channel status sync completed. Code:', code);
  },
  onCommunityChannelsSyncCompleted() {
    // Called when community channel sync completes
    console.log('Community channels sync completed');
  },
}));
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/syncReadStatus.md`
- Document / heading: Sync read status across devices / Send a read status sync request
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Mark messages as read and sync the status:

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.clearUnreadCount();
if (code === 0) {
  console.log('Read status synced');
}
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/syncReadStatus.md`
- Document / heading: Sync read status across devices / Listen for read status sync events
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When another device clears the unread count for a channel, your current device receives a notification:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('sync-handler', new ChannelHandler({
  onChannelStatusSyncCompleted({ code }) {
    // Called when channel status data (including read status) finishes syncing
    console.log('Channel status sync completed. Code:', code);
  },
  onCommunityChannelsSyncCompleted() {
    // Called when community channel sync completes
    console.log('Community channels sync completed');
  },
}));
```

### `NCEngine.addChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/syncReadStatus.md`
- Document / heading: Sync read status across devices / Listen for read status sync events
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When another device clears the unread count for a channel, your current device receives a notification:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('sync-handler', new ChannelHandler({
  onChannelStatusSyncCompleted({ code }) {
    // Called when channel status data (including read status) finishes syncing
    console.log('Channel status sync completed. Code:', code);
  },
  onCommunityChannelsSyncCompleted() {
    // Called when community channel sync completes
    console.log('Community channels sync completed');
  },
}));
```

### `channel.clearUnreadCount`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/syncReadStatus.md`
- Document / heading: Sync read status across devices / Send a read status sync request
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Mark messages as read and sync the status:

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.clearUnreadCount();
if (code === 0) {
  console.log('Read status synced');
}
```

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/typing-status.md`
- Document / heading: Send typing indicators / Listen for typing status
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `ChannelHandler` to detect when the other user starts typing:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('typing-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('User is typing in channel:', channelIdentifier, userTypingStatus);
  },
}));
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/typing-status.md`
- Document / heading: Send typing indicators / Send typing status
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Notify the other user that the current user is typing:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `typingMessageType` | `string` | Yes | The message type being composed (e.g., `'RC:TxtMsg'` for text) |

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
await channel.sendTypingStatus('RC:TxtMsg');
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/typing-status.md`
- Document / heading: Send typing indicators / Listen for typing status
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `ChannelHandler` to detect when the other user starts typing:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('typing-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('User is typing in channel:', channelIdentifier, userTypingStatus);
  },
}));
```

### `NCEngine.addChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/typing-status.md`
- Document / heading: Send typing indicators / Listen for typing status
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `ChannelHandler` to detect when the other user starts typing:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('typing-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('User is typing in channel:', channelIdentifier, userTypingStatus);
  },
}));
```

### `NCEngine.removeChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/typing-status.md`
- Document / heading: Send typing indicators / Listen for typing status
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `ChannelHandler` to detect when the other user starts typing:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('typing-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('User is typing in channel:', channelIdentifier, userTypingStatus);
  },
}));
```

### `channel.sendTypingStatus`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/typing-status.md`
- Document / heading: Send typing indicators / Send typing status
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Notify the other user that the current user is typing:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `typingMessageType` | `string` | Yes | The message type being composed (e.g., `'RC:TxtMsg'` for text) |

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
await channel.sendTypingStatus('RC:TxtMsg');
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/unread.md`
- Document / heading: Unread message count / Get total unread count
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const { code, data: totalUnread } = await BaseChannel.getTotalUnreadCount();
if (code === 0) {
  console.log('Total unread:', totalUnread);
} else {
  console.log('Failed to get unread count. Code:', code);
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/unread.md`
- Document / heading: Unread message count / Get unread count by DND level
- Browser UAT: `unknown`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `levels` | `ChannelNoDisturbLevel[]` | Yes | DND levels to include in the count |
| `channelTypes` | `ChannelType[]` | Yes | Channel types to include in the count |

Example excerpt:

```ts
import { BaseChannel, ChannelNoDisturbLevel, ChannelType } from '@nexconn/chat';

const { code, data: unreadCount } = await BaseChannel.getChannelsUnreadCountByNoDisturbLevel({
  levels: [ChannelNoDisturbLevel.DEFAULT],
  channelTypes: [ChannelType.Private, ChannelType.Group],
});
if (code === 0) {
  console.log('Unread count:', unreadCount);
}
```

### `BaseChannel.getChannelsUnreadCountByNoDisturbLevel`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/unread.md`
- Document / heading: Unread message count / Get unread count by DND level
- Browser UAT: `unknown`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `levels` | `ChannelNoDisturbLevel[]` | Yes | DND levels to include in the count |
| `channelTypes` | `ChannelType[]` | Yes | Channel types to include in the count |

Example excerpt:

```ts
import { BaseChannel, ChannelNoDisturbLevel, ChannelType } from '@nexconn/chat';

const { code, data: unreadCount } = await BaseChannel.getChannelsUnreadCountByNoDisturbLevel({
  levels: [ChannelNoDisturbLevel.DEFAULT],
  channelTypes: [ChannelType.Private, ChannelType.Group],
});
if (code === 0) {
  console.log('Unread count:', unreadCount);
}
```

### `BaseChannel.getTotalUnreadCount`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/unread.md`
- Document / heading: Unread message count / Get total unread count
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const { code, data: totalUnread } = await BaseChannel.getTotalUnreadCount();
if (code === 0) {
  console.log('Total unread:', totalUnread);
} else {
  console.log('Failed to get unread count. Code:', code);
}
```

### `ChannelNoDisturbLevel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/unread.md`
- Document / heading: Unread message count / Get unread count by DND level
- Browser UAT: `unknown`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `levels` | `ChannelNoDisturbLevel[]` | Yes | DND levels to include in the count |
| `channelTypes` | `ChannelType[]` | Yes | Channel types to include in the count |

Example excerpt:

```ts
import { BaseChannel, ChannelNoDisturbLevel, ChannelType } from '@nexconn/chat';

const { code, data: unreadCount } = await BaseChannel.getChannelsUnreadCountByNoDisturbLevel({
  levels: [ChannelNoDisturbLevel.DEFAULT],
  channelTypes: [ChannelType.Private, ChannelType.Group],
});
if (code === 0) {
  console.log('Unread count:', unreadCount);
}
```

### `ChannelNoDisturbLevel.ALL_MESSAGE`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/unread.md`
- Document / heading: Unread message count / ChannelNoDisturbLevel` values
- Browser UAT: `unknown`
- Confidence: `low`

### `ChannelNoDisturbLevel.DEFAULT`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/unread.md`
- Document / heading: Unread message count / ChannelNoDisturbLevel` values
- Browser UAT: `unknown`
- Confidence: `low`

### `ChannelNoDisturbLevel.MENTION`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/unread.md`
- Document / heading: Unread message count / ChannelNoDisturbLevel` values
- Browser UAT: `unknown`
- Confidence: `low`

### `ChannelNoDisturbLevel.MENTION_ALL`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/unread.md`
- Document / heading: Unread message count / ChannelNoDisturbLevel` values
- Browser UAT: `unknown`
- Confidence: `low`

### `ChannelNoDisturbLevel.MENTION_USERS`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/unread.md`
- Document / heading: Unread message count / ChannelNoDisturbLevel` values
- Browser UAT: `unknown`
- Confidence: `low`

### `ChannelNoDisturbLevel.MUTED`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `channel/unread.md`
- Document / heading: Unread message count / ChannelNoDisturbLevel` values
- Browser UAT: `unknown`
- Confidence: `low`

### `ChannelType`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `channel/unread.md`
- Document / heading: Unread message count / Get unread count by DND level
- Browser UAT: `unknown`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `levels` | `ChannelNoDisturbLevel[]` | Yes | DND levels to include in the count |
| `channelTypes` | `ChannelType[]` | Yes | Channel types to include in the count |

Example excerpt:

```ts
import { BaseChannel, ChannelNoDisturbLevel, ChannelType } from '@nexconn/chat';

const { code, data: unreadCount } = await BaseChannel.getChannelsUnreadCountByNoDisturbLevel({
  levels: [ChannelNoDisturbLevel.DEFAULT],
  channelTypes: [ChannelType.Private, ChannelType.Group],
});
if (code === 0) {
  console.log('Unread count:', unreadCount);
}
```

## community-channel

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/chat.md`
- Document / heading: Send and receive messages / Send a message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Messages in community channels are sent to a specific subchannel. Use `CommunitySubChannel` with the community ID and subchannel ID.

Example excerpt:

```ts
import { CommunitySubChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const params = new SendTextMessageParams({ text: 'Hello, subchannel!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/chat.md`
- Document / heading: Send and receive messages / Send a media message
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel, Helper } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const result = await Helper.createSendImageMessageParams(file); // file: File object
if (result.isOk) {
  const params = result.data;
  params.onUploadProgress = (progress) => {
    console.log('Upload progress:', progress);
  };
  const { code, data } = await channel.sendMediaMessage(params);
  if (code === 0) {
    console.log('Media message sent:', data);
  }
}
```

### `Helper`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/chat.md`
- Document / heading: Send and receive messages / Send a media message
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel, Helper } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const result = await Helper.createSendImageMessageParams(file); // file: File object
if (result.isOk) {
  const params = result.data;
  params.onUploadProgress = (progress) => {
    console.log('Upload progress:', progress);
  };
  const { code, data } = await channel.sendMediaMessage(params);
  if (code === 0) {
    console.log('Media message sent:', data);
  }
}
```

### `Helper.createSendImageMessageParams`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/chat.md`
- Document / heading: Send and receive messages / Send a media message
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel, Helper } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const result = await Helper.createSendImageMessageParams(file); // file: File object
if (result.isOk) {
  const params = result.data;
  params.onUploadProgress = (progress) => {
    console.log('Upload progress:', progress);
  };
  const { code, data } = await channel.sendMediaMessage(params);
  if (code === 0) {
    console.log('Media message sent:', data);
  }
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/chat.md`
- Document / heading: Send and receive messages / Receive messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: All incoming messages (including community channel messages) arrive through the global message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('community-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      console.log('Received:', msg);
    });
  },
}));
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/chat.md`
- Document / heading: Send and receive messages / Receive messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: All incoming messages (including community channel messages) arrive through the global message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('community-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      console.log('Received:', msg);
    });
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/chat.md`
- Document / heading: Send and receive messages / Receive messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: All incoming messages (including community channel messages) arrive through the global message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('community-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      console.log('Received:', msg);
    });
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/chat.md`
- Document / heading: Send and receive messages / Receive messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: All incoming messages (including community channel messages) arrive through the global message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('community-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      console.log('Received:', msg);
    });
  },
}));
```

### `SendTextMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/chat.md`
- Document / heading: Send and receive messages / Send a message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Messages in community channels are sent to a specific subchannel. Use `CommunitySubChannel` with the community ID and subchannel ID.

Example excerpt:

```ts
import { CommunitySubChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const params = new SendTextMessageParams({ text: 'Hello, subchannel!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `channel.sendMediaMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/chat.md`
- Document / heading: Send and receive messages / Send a media message
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel, Helper } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const result = await Helper.createSendImageMessageParams(file); // file: File object
if (result.isOk) {
  const params = result.data;
  params.onUploadProgress = (progress) => {
    console.log('Upload progress:', progress);
  };
  const { code, data } = await channel.sendMediaMessage(params);
  if (code === 0) {
    console.log('Media message sent:', data);
  }
}
```

### `channel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/chat.md`
- Document / heading: Send and receive messages / Send a message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Messages in community channels are sent to a specific subchannel. Use `CommunitySubChannel` with the community ID and subchannel ID.

Example excerpt:

```ts
import { CommunitySubChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const params = new SendTextMessageParams({ text: 'Hello, subchannel!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `messages.forEach`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/chat.md`
- Document / heading: Send and receive messages / Receive messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: All incoming messages (including community channel messages) arrive through the global message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('community-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      console.log('Received:', msg);
    });
  },
}));
```

### `NCDefault`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/create.md`
- Document / heading: Create a community channel / Create a subchannel (server API)
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each community channel comes with a default `NCDefault` subchannel. Use the Server API to create additional subchannels:

### `NCDefault`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/create.md`
- Document / heading: Create a community channel / Default subchannel
- Browser UAT: `auto`
- Confidence: `low`
- Summary: Every community channel has a default `NCDefault` subchannel that:

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/delete-message.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view only. Other participants still see the messages:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/delete-message.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view only. Other participants still see the messages:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/delete-message.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view only. Other participants still see the messages:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/delete-message.md`
- Document / heading: Delete messages / Delete messages by timestamp
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Delete all messages before a given timestamp from your own view only:

Example excerpt:

```ts
import { CommunitySubChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');
const { code } = await channel.deleteMessagesForMeByTimestamp({ timestamp: Date.now() });
if (code === 0) {
  console.log('Messages cleared');
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/delete-message.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view only. Other participants still see the messages:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/delete-message.md`
- Document / heading: Delete messages / Delete messages by timestamp
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Delete all messages before a given timestamp from your own view only:

Example excerpt:

```ts
import { CommunitySubChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');
const { code } = await channel.deleteMessagesForMeByTimestamp({ timestamp: Date.now() });
if (code === 0) {
  console.log('Messages cleared');
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/delete-message.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view only. Other participants still see the messages:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `channel.deleteMessagesForMe`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/delete-message.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view only. Other participants still see the messages:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `channel.deleteMessagesForMeByTimestamp`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/delete-message.md`
- Document / heading: Delete messages / Delete messages by timestamp
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Delete all messages before a given timestamp from your own view only:

Example excerpt:

```ts
import { CommunitySubChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');
const { code } = await channel.deleteMessagesForMeByTimestamp({ timestamp: Date.now() });
if (code === 0) {
  console.log('Messages cleared');
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/delete-message.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view only. Other participants still see the messages:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/do-not-disturb.md`
- Document / heading: Set DND for a community or subchannel / Get the DND setting
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The current DND level is available as the `noDisturbLevel` property on the channel object (populated after fetching the channel list):

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { data: channels } = await query.loadNextPage();

const channel = channels?.find(ch => ch.channelId === '<subChannelId>');
if (channel) {
  console.log('Current DND level:', channel.noDisturbLevel);
}
```

### `BaseChannel.createChannelsQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/do-not-disturb.md`
- Document / heading: Set DND for a community or subchannel / Get the DND setting
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The current DND level is available as the `noDisturbLevel` property on the channel object (populated after fetching the channel list):

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { data: channels } = await query.loadNextPage();

const channel = channels?.find(ch => ch.channelId === '<subChannelId>');
if (channel) {
  console.log('Current DND level:', channel.noDisturbLevel);
}
```

### `ChannelNoDisturbLevel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/do-not-disturb.md`
- Document / heading: Set DND for a community or subchannel / Set DND for the current user in a community channel
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunityChannel, ChannelNoDisturbLevel } from '@nexconn/chat';

const community = new CommunityChannel('<communityId>');
const { code } = await community.setNoDisturbLevel(ChannelNoDisturbLevel.MUTED);
if (code === 0) {
  console.log('DND set for community channel');
}
```

### `ChannelNoDisturbLevel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/do-not-disturb.md`
- Document / heading: Set DND for a community or subchannel / Set DND for the current user in a community subchannel
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel, ChannelNoDisturbLevel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');
const { code } = await channel.setNoDisturbLevel(ChannelNoDisturbLevel.MENTION);
if (code === 0) {
  console.log('DND set for subchannel');
}
```

### `CommunityChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/do-not-disturb.md`
- Document / heading: Set DND for a community or subchannel / Set DND for the current user in a community channel
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunityChannel, ChannelNoDisturbLevel } from '@nexconn/chat';

const community = new CommunityChannel('<communityId>');
const { code } = await community.setNoDisturbLevel(ChannelNoDisturbLevel.MUTED);
if (code === 0) {
  console.log('DND set for community channel');
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/do-not-disturb.md`
- Document / heading: Set DND for a community or subchannel / Set DND for the current user in a community subchannel
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel, ChannelNoDisturbLevel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');
const { code } = await channel.setNoDisturbLevel(ChannelNoDisturbLevel.MENTION);
if (code === 0) {
  console.log('DND set for subchannel');
}
```

### `channel.setNoDisturbLevel`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/do-not-disturb.md`
- Document / heading: Set DND for a community or subchannel / Set DND for the current user in a community subchannel
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel, ChannelNoDisturbLevel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');
const { code } = await channel.setNoDisturbLevel(ChannelNoDisturbLevel.MENTION);
if (code === 0) {
  console.log('DND set for subchannel');
}
```

### `community.setNoDisturbLevel`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/do-not-disturb.md`
- Document / heading: Set DND for a community or subchannel / Set DND for the current user in a community channel
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunityChannel, ChannelNoDisturbLevel } from '@nexconn/chat';

const community = new CommunityChannel('<communityId>');
const { code } = await community.setNoDisturbLevel(ChannelNoDisturbLevel.MUTED);
if (code === 0) {
  console.log('DND set for community channel');
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/do-not-disturb.md`
- Document / heading: Set DND for a community or subchannel / Get the DND setting
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The current DND level is available as the `noDisturbLevel` property on the channel object (populated after fetching the channel list):

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { data: channels } = await query.loadNextPage();

const channel = channels?.find(ch => ch.channelId === '<subChannelId>');
if (channel) {
  console.log('Current DND level:', channel.noDisturbLevel);
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Update message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object, then call `message.setMetadata()`:

Example excerpt:

```ts
import {
  CommunitySubChannel,
  BaseChannel,
  SendTextMessageParams,
  Message,
} from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  const { code: metaCode } = await page.data[0].setMetadata({ reaction_like: 'user1' });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Update message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object, then call `message.setMetadata()`:

Example excerpt:

```ts
import {
  CommunitySubChannel,
  BaseChannel,
  SendTextMessageParams,
  Message,
} from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  const { code: metaCode } = await page.data[0].setMetadata({ reaction_like: 'user1' });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Update message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object, then call `message.setMetadata()`:

Example excerpt:

```ts
import {
  CommunitySubChannel,
  BaseChannel,
  SendTextMessageParams,
  Message,
} from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  const { code: metaCode } = await page.data[0].setMetadata({ reaction_like: 'user1' });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Update message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object, then call `message.setMetadata()`:

Example excerpt:

```ts
import {
  CommunitySubChannel,
  BaseChannel,
  SendTextMessageParams,
  Message,
} from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  const { code: metaCode } = await page.data[0].setMetadata({ reaction_like: 'user1' });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Update message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object, then call `message.setMetadata()`:

Example excerpt:

```ts
import {
  CommunitySubChannel,
  BaseChannel,
  SendTextMessageParams,
  Message,
} from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  const { code: metaCode } = await page.data[0].setMetadata({ reaction_like: 'user1' });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive community channel message metadata change events:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('community-meta-handler', new MessageHandler({
  onCommunityChannelMessageMetadataChanged({ messages }) {
    console.log('Community channel metadata updated:', messages);
  },
}));

// Remove the handler when no longer needed
NCEngine.removeMessageHandler('community-meta-handler');
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive community channel message metadata change events:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('community-meta-handler', new MessageHandler({
  onCommunityChannelMessageMetadataChanged({ messages }) {
    console.log('Community channel metadata updated:', messages);
  },
}));

// Remove the handler when no longer needed
NCEngine.removeMessageHandler('community-meta-handler');
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive community channel message metadata change events:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('community-meta-handler', new MessageHandler({
  onCommunityChannelMessageMetadataChanged({ messages }) {
    console.log('Community channel metadata updated:', messages);
  },
}));

// Remove the handler when no longer needed
NCEngine.removeMessageHandler('community-meta-handler');
```

### `NCEngine.removeMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive community channel message metadata change events:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('community-meta-handler', new MessageHandler({
  onCommunityChannelMessageMetadataChanged({ messages }) {
    console.log('Community channel metadata updated:', messages);
  },
}));

// Remove the handler when no longer needed
NCEngine.removeMessageHandler('community-meta-handler');
```

### `SendTextMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Update message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object, then call `message.setMetadata()`:

Example excerpt:

```ts
import {
  CommunitySubChannel,
  BaseChannel,
  SendTextMessageParams,
  Message,
} from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  const { code: metaCode } = await page.data[0].setMetadata({ reaction_like: 'user1' });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}
```

### `channel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Update message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object, then call `message.setMetadata()`:

Example excerpt:

```ts
import {
  CommunitySubChannel,
  BaseChannel,
  SendTextMessageParams,
  Message,
} from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  const { code: metaCode } = await page.data[0].setMetadata({ reaction_like: 'user1' });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}
```

### `message.deleteMetadata`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Remove message metadata keys
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Call `message.deleteMetadata()` to remove specific keys:

Example excerpt:

```ts
const { code } = await sentMessage.deleteMetadata(['reaction_like']);
if (code === 0) {
  console.log('Metadata key removed');
}
```

### `message.setMetadata`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Update message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object, then call `message.setMetadata()`:

Example excerpt:

```ts
import {
  CommunitySubChannel,
  BaseChannel,
  SendTextMessageParams,
  Message,
} from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  const { code: metaCode } = await page.data[0].setMetadata({ reaction_like: 'user1' });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Update message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object, then call `message.setMetadata()`:

Example excerpt:

```ts
import {
  CommunitySubChannel,
  BaseChannel,
  SendTextMessageParams,
  Message,
} from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  const { code: metaCode } = await page.data[0].setMetadata({ reaction_like: 'user1' });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}
```

### `sentMessage.deleteMetadata`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Remove message metadata keys
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Call `message.deleteMetadata()` to remove specific keys:

Example excerpt:

```ts
const { code } = await sentMessage.deleteMetadata(['reaction_like']);
if (code === 0) {
  console.log('Metadata key removed');
}
```

### `sentMessage.setMetadata`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/expand-message.md`
- Document / heading: Manage message metadata / Update message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object, then call `message.setMetadata()`:

Example excerpt:

```ts
import {
  CommunitySubChannel,
  BaseChannel,
  SendTextMessageParams,
  Message,
} from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  const { code: metaCode } = await page.data[0].setMetadata({ reaction_like: 'user1' });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}
```

### `CommunityChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/get-channel-list.md`
- Document / heading: Get subchannels / Get the subchannel list
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Returns an array of `CommunitySubChannel` objects. Each contains:

Example excerpt:

```ts
import { CommunityChannel } from '@nexconn/chat';

const community = new CommunityChannel('<communityId>');
const { code, data } = await community.getSubChannels();
if (code === 0) {
  console.log('Subchannels:', data);
} else {
  console.log('Failed to get subchannels. Code:', code);
}
```

### `community.getSubChannels`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/get-channel-list.md`
- Document / heading: Get subchannels / Get the subchannel list
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Returns an array of `CommunitySubChannel` objects. Each contains:

Example excerpt:

```ts
import { CommunityChannel } from '@nexconn/chat';

const community = new CommunityChannel('<communityId>');
const { code, data } = await community.getSubChannels();
if (code === 0) {
  console.log('Subchannels:', data);
} else {
  console.log('Failed to get subchannels. Code:', code);
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/get-history-message.md`
- Document / heading: Get remote messages / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Call `loadNextPage()` again on the same query object to fetch the next page. The query automatically tracks the last fetched position.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelIdentifier` | `ChannelIdentifier` | Yes | Use `channel.identifier` |
| `startTime` | `number` | No | Unix timestamp in milliseconds. Defines the starting point for paginated history. |
| `pageSize` | `number` | No | Number of messages (1–100). Default: `20`. |
| `isAscending` | `boolean` | No | `false` for newest first, `true` for oldest first. Default: `false`. |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Fetches messages before this timestamp
  pageSize: 20,          // Number of messages per page (1–100)
  isAscending: false,    // false: newest first (default), true: oldest first
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/get-history-message.md`
- Document / heading: Get remote messages / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Call `loadNextPage()` again on the same query object to fetch the next page. The query automatically tracks the last fetched position.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelIdentifier` | `ChannelIdentifier` | Yes | Use `channel.identifier` |
| `startTime` | `number` | No | Unix timestamp in milliseconds. Defines the starting point for paginated history. |
| `pageSize` | `number` | No | Number of messages (1–100). Default: `20`. |
| `isAscending` | `boolean` | No | `false` for newest first, `true` for oldest first. Default: `false`. |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Fetches messages before this timestamp
  pageSize: 20,          // Number of messages per page (1–100)
  isAscending: false,    // false: newest first (default), true: oldest first
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/get-history-message.md`
- Document / heading: Get remote messages / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Call `loadNextPage()` again on the same query object to fetch the next page. The query automatically tracks the last fetched position.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelIdentifier` | `ChannelIdentifier` | Yes | Use `channel.identifier` |
| `startTime` | `number` | No | Unix timestamp in milliseconds. Defines the starting point for paginated history. |
| `pageSize` | `number` | No | Number of messages (1–100). Default: `20`. |
| `isAscending` | `boolean` | No | `false` for newest first, `true` for oldest first. Default: `false`. |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Fetches messages before this timestamp
  pageSize: 20,          // Number of messages per page (1–100)
  isAscending: false,    // false: newest first (default), true: oldest first
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/get-history-message.md`
- Document / heading: Get remote messages / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Call `loadNextPage()` again on the same query object to fetch the next page. The query automatically tracks the last fetched position.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelIdentifier` | `ChannelIdentifier` | Yes | Use `channel.identifier` |
| `startTime` | `number` | No | Unix timestamp in milliseconds. Defines the starting point for paginated history. |
| `pageSize` | `number` | No | Number of messages (1–100). Default: `20`. |
| `isAscending` | `boolean` | No | `false` for newest first, `true` for oldest first. Default: `false`. |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Fetches messages before this timestamp
  pageSize: 20,          // Number of messages per page (1–100)
  isAscending: false,    // false: newest first (default), true: oldest first
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/get-history-message.md`
- Document / heading: Get remote messages / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Call `loadNextPage()` again on the same query object to fetch the next page. The query automatically tracks the last fetched position.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelIdentifier` | `ChannelIdentifier` | Yes | Use `channel.identifier` |
| `startTime` | `number` | No | Unix timestamp in milliseconds. Defines the starting point for paginated history. |
| `pageSize` | `number` | No | Number of messages (1–100). Default: `20`. |
| `isAscending` | `boolean` | No | `false` for newest first, `true` for oldest first. Default: `false`. |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Fetches messages before this timestamp
  pageSize: 20,          // Number of messages per page (1–100)
  isAscending: false,    // false: newest first (default), true: oldest first
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `CommunityChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/get-unread-count.md`
- Document / heading: Get unread count / Get the total unread count for all community channels
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunityChannel } from '@nexconn/chat';

const { code, data: totalUnread } = await CommunityChannel.getTotalUnreadCount();
if (code === 0) {
  console.log('Total community unread:', totalUnread);
}
```

### `CommunityChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/get-unread-count.md`
- Document / heading: Get unread count / Get unread count for a specific community channel
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const community = new CommunityChannel('<communityId>');
const { code, data: unread } = await community.getUnreadCount();
if (code === 0) {
  console.log('Unread count:', unread);
}
```

### `CommunityChannel.getTotalUnreadCount`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/get-unread-count.md`
- Document / heading: Get unread count / Get the total unread count for all community channels
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunityChannel } from '@nexconn/chat';

const { code, data: totalUnread } = await CommunityChannel.getTotalUnreadCount();
if (code === 0) {
  console.log('Total community unread:', totalUnread);
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/get-unread-count.md`
- Document / heading: Get unread count / Get unread count for a specific subchannel
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');
const { code, data: reloadedChannel } = await channel.reload();
if (code === 0 && reloadedChannel) {
  console.log('Subchannel unread:', reloadedChannel.unreadCount);
}
```

### `channel.reload`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/get-unread-count.md`
- Document / heading: Get unread count / Get unread count for a specific subchannel
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');
const { code, data: reloadedChannel } = await channel.reload();
if (code === 0 && reloadedChannel) {
  console.log('Subchannel unread:', reloadedChannel.unreadCount);
}
```

### `community.getUnreadCount`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/get-unread-count.md`
- Document / heading: Get unread count / Get unread count for a specific community channel
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const community = new CommunityChannel('<communityId>');
const { code, data: unread } = await community.getUnreadCount();
if (code === 0) {
  console.log('Unread count:', unread);
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/get-unread-message.md`
- Document / heading: Unread message list is not available on Web / Get recent messages
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Retrieve recent messages from the server
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { isOk, data } = await query.loadNextPage();
if (isOk) {
  console.log('Recent messages:', data.data);
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/get-unread-message.md`
- Document / heading: Unread message list is not available on Web / Get recent messages
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Retrieve recent messages from the server
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { isOk, data } = await query.loadNextPage();
if (isOk) {
  console.log('Recent messages:', data.data);
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/get-unread-message.md`
- Document / heading: Unread message list is not available on Web / Get recent messages
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Retrieve recent messages from the server
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { isOk, data } = await query.loadNextPage();
if (isOk) {
  console.log('Recent messages:', data.data);
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/get-unread-message.md`
- Document / heading: Unread message list is not available on Web / Get recent messages
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Retrieve recent messages from the server
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { isOk, data } = await query.loadNextPage();
if (isOk) {
  console.log('Recent messages:', data.data);
}
```

### `channel.clearUnreadCount`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/get-unread-message.md`
- Document / heading: Unread message list is not available on Web / Clear unread count after reading
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: After the user reads messages, clear the unread count:

Example excerpt:

```ts
const { code } = await channel.clearUnreadCount();
if (code === 0) {
  console.log('Unread count cleared');
}
```

### `channel.reload`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/get-unread-message.md`
- Document / heading: Unread message list is not available on Web / Get unread count
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: To get the number of unread messages without fetching their content:

Example excerpt:

```ts
const { isOk, data: newInstance } = await channel.reload();
console.log('Unread count': newInstance.unreadCount);
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/get-unread-message.md`
- Document / heading: Unread message list is not available on Web / Get recent messages
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// Retrieve recent messages from the server
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { isOk, data } = await query.loadNextPage();
if (isOk) {
  console.log('Recent messages:', data.data);
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
      ConnectionStatusHandler,
      MessageHandler,
      ChannelHandler,
    } from '@nexconn/chat';
```

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Set up listeners
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After initialization, register event listeners before connecting.

Example excerpt:

```ts
// Connection status listener
NCEngine.addConnectionStatusHandler('ug-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }): void {
    console.log('Connection status:', status, 'code:', code);
  },
}));

// Message listener
NCEngine.addMessageHandler('ug-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    console.log('Messages received:', messages);
  },
}));

// Community channel status listener (includes sync completion notification)
NCEngine.addChannelHandler('ug-handler', new ChannelHandler({
  onCommunityChannelsSyncCompleted(): void {
    console.log('Community channel list sync complete');
  },
}));
```

### `CommunityChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
      ConnectionStatusHandler,
      MessageHandler,
      ChannelHandler,
    } from '@nexconn/chat';
```

### `CommunityChannel.getTotalUnreadCount`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Get the total unread count
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
const { code, data: unreadCount } = await CommunityChannel.getTotalUnreadCount();
if (code === 0) {
  console.log('Community channels total unread:', unreadCount);
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
      ConnectionStatusHandler,
      MessageHandler,
      ChannelHandler,
    } from '@nexconn/chat';
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Send a message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Send a text message to a community subchannel:

Example excerpt:

```ts
import { CommunitySubChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const params = new SendTextMessageParams({ text: 'Hello, community!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `ConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
      ConnectionStatusHandler,
      MessageHandler,
      ChannelHandler,
    } from '@nexconn/chat';
```

### `ConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Set up listeners
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After initialization, register event listeners before connecting.

Example excerpt:

```ts
// Connection status listener
NCEngine.addConnectionStatusHandler('ug-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }): void {
    console.log('Connection status:', status, 'code:', code);
  },
}));

// Message listener
NCEngine.addMessageHandler('ug-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    console.log('Messages received:', messages);
  },
}));

// Community channel status listener (includes sync completion notification)
NCEngine.addChannelHandler('ug-handler', new ChannelHandler({
  onCommunityChannelsSyncCompleted(): void {
    console.log('Community channel list sync complete');
  },
}));
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
      ConnectionStatusHandler,
      MessageHandler,
      ChannelHandler,
    } from '@nexconn/chat';
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
      ConnectionStatusHandler,
      MessageHandler,
      ChannelHandler,
    } from '@nexconn/chat';
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Set up listeners
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After initialization, register event listeners before connecting.

Example excerpt:

```ts
// Connection status listener
NCEngine.addConnectionStatusHandler('ug-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }): void {
    console.log('Connection status:', status, 'code:', code);
  },
}));

// Message listener
NCEngine.addMessageHandler('ug-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    console.log('Messages received:', messages);
  },
}));

// Community channel status listener (includes sync completion notification)
NCEngine.addChannelHandler('ug-handler', new ChannelHandler({
  onCommunityChannelsSyncCompleted(): void {
    console.log('Community channel list sync complete');
  },
}));
```

### `MessageType`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
      ConnectionStatusHandler,
      MessageHandler,
      ChannelHandler,
    } from '@nexconn/chat';
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
      ConnectionStatusHandler,
      MessageHandler,
      ChannelHandler,
    } from '@nexconn/chat';
```

### `NCEngine.addChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Set up listeners
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After initialization, register event listeners before connecting.

Example excerpt:

```ts
// Connection status listener
NCEngine.addConnectionStatusHandler('ug-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }): void {
    console.log('Connection status:', status, 'code:', code);
  },
}));

// Message listener
NCEngine.addMessageHandler('ug-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    console.log('Messages received:', messages);
  },
}));

// Community channel status listener (includes sync completion notification)
NCEngine.addChannelHandler('ug-handler', new ChannelHandler({
  onCommunityChannelsSyncCompleted(): void {
    console.log('Community channel list sync complete');
  },
}));
```

### `NCEngine.addConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Set up listeners
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After initialization, register event listeners before connecting.

Example excerpt:

```ts
// Connection status listener
NCEngine.addConnectionStatusHandler('ug-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }): void {
    console.log('Connection status:', status, 'code:', code);
  },
}));

// Message listener
NCEngine.addMessageHandler('ug-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    console.log('Messages received:', messages);
  },
}));

// Community channel status listener (includes sync completion notification)
NCEngine.addChannelHandler('ug-handler', new ChannelHandler({
  onCommunityChannelsSyncCompleted(): void {
    console.log('Community channel list sync complete');
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Set up listeners
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After initialization, register event listeners before connecting.

Example excerpt:

```ts
// Connection status listener
NCEngine.addConnectionStatusHandler('ug-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }): void {
    console.log('Connection status:', status, 'code:', code);
  },
}));

// Message listener
NCEngine.addMessageHandler('ug-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    console.log('Messages received:', messages);
  },
}));

// Community channel status listener (includes sync completion notification)
NCEngine.addChannelHandler('ug-handler', new ChannelHandler({
  onCommunityChannelsSyncCompleted(): void {
    console.log('Community channel list sync complete');
  },
}));
```

### `NCEngine.connect`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Connect
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Obtain an access token from the Server API, then connect:

Example excerpt:

```ts
NCEngine.connect({ token: '<Your-Token>' }).then((res) => {
  if (res.code === 0) {
    console.log('Connected. User ID:', res.data?.userId);
  } else {
    console.warn('Connection failed. Code:', res.code);
  }
});
```

### `NCEngine.disconnect`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Disconnect
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
await NCEngine.disconnect();
console.log('Disconnected');
```

### `NCEngine.initialize`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Initialize
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Call the initialization method **exactly once** during the app lifecycle:

Example excerpt:

```ts
NCEngine.initialize({ appKey: '<Your-App-Key>' });
```

### `SendTextMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Send a message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Send a text message to a community subchannel:

Example excerpt:

```ts
import { CommunitySubChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const params = new SendTextMessageParams({ text: 'Hello, community!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `TextMessageContent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
      ConnectionStatusHandler,
      MessageHandler,
      ChannelHandler,
    } from '@nexconn/chat';
```

### `channel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Send a message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Send a text message to a community subchannel:

Example excerpt:

```ts
import { CommunitySubChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const params = new SendTextMessageParams({ text: 'Hello, community!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/integration.md`
- Document / heading: Quick start: Community channel / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { BaseChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to update
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to update
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `BaseChannel.updateMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to update
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to update
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to update
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to update
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `TextMessageContent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to update
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to update
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/monitor-channel-status.md`
- Document / heading: Monitor subchannel status changes / Register a subchannel status listener
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('channel-status-handler', new ChannelHandler({
  onCommunitySubChannelTypeChanged({ info }) {
    console.log('Subchannel type changed:', info);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('User kicked from subchannel:', info);
  },
  onCommunityChannelsSyncCompleted() {
    console.log('Community channels sync completed');
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/monitor-channel-status.md`
- Document / heading: Monitor subchannel status changes / Register a subchannel status listener
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('channel-status-handler', new ChannelHandler({
  onCommunitySubChannelTypeChanged({ info }) {
    console.log('Subchannel type changed:', info);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('User kicked from subchannel:', info);
  },
  onCommunityChannelsSyncCompleted() {
    console.log('Community channels sync completed');
  },
}));
```

### `NCEngine.addChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/monitor-channel-status.md`
- Document / heading: Monitor subchannel status changes / Register a subchannel status listener
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('channel-status-handler', new ChannelHandler({
  onCommunitySubChannelTypeChanged({ info }) {
    console.log('Subchannel type changed:', info);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('User kicked from subchannel:', info);
  },
  onCommunityChannelsSyncCompleted() {
    console.log('Community channels sync completed');
  },
}));
```

### `NCEngine.removeChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/monitor-channel-status.md`
- Document / heading: Monitor subchannel status changes / Remove the listener
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
NCEngine.removeChannelHandler('channel-status-handler');
```

### `onCommunityChannelsSyncCompleted`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `community-channel/monitor-channel-status.md`
- Document / heading: Monitor subchannel status changes / Event callbacks
- Browser UAT: `requires-auth`
- Confidence: `low`

### `onCommunitySubChannelDeleted`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `community-channel/monitor-channel-status.md`
- Document / heading: Monitor subchannel status changes / Event callbacks
- Browser UAT: `requires-auth`
- Confidence: `low`

### `onCommunitySubChannelTypeChanged`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `community-channel/monitor-channel-status.md`
- Document / heading: Monitor subchannel status changes / Event callbacks
- Browser UAT: `requires-auth`
- Confidence: `low`

### `onCommunitySubChannelUserKicked`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `community-channel/monitor-channel-status.md`
- Document / heading: Monitor subchannel status changes / Event callbacks
- Browser UAT: `requires-auth`
- Confidence: `low`

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/monitor-user-group-status.md`
- Document / heading: Monitor user group status changes / Register a channel status listener
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: User group status events are delivered through the `ChannelHandler`. The current SDK provides community subchannel-level events:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('community-status-handler', new ChannelHandler({
  onCommunitySubChannelTypeChanged({ info }) {
    console.log('Subchannel type changed:', info);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('User kicked from subchannel:', info);
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/monitor-user-group-status.md`
- Document / heading: Monitor user group status changes / Register a channel status listener
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: User group status events are delivered through the `ChannelHandler`. The current SDK provides community subchannel-level events:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('community-status-handler', new ChannelHandler({
  onCommunitySubChannelTypeChanged({ info }) {
    console.log('Subchannel type changed:', info);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('User kicked from subchannel:', info);
  },
}));
```

### `NCEngine.addChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/monitor-user-group-status.md`
- Document / heading: Monitor user group status changes / Register a channel status listener
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: User group status events are delivered through the `ChannelHandler`. The current SDK provides community subchannel-level events:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('community-status-handler', new ChannelHandler({
  onCommunitySubChannelTypeChanged({ info }) {
    console.log('Subchannel type changed:', info);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('User kicked from subchannel:', info);
  },
}));
```

### `NCEngine.removeChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/monitor-user-group-status.md`
- Document / heading: Monitor user group status changes / Remove the listener
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
NCEngine.removeChannelHandler('community-status-handler');
```

### `CommunityChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/overview.md`
- Document / heading: Community channel overview / Architecture
- Browser UAT: `auto`
- Confidence: `low`
- Summary: A community channel has the following structure:

### `CommunityChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/overview.md`
- Document / heading: Community channel overview / Channel classes
- Browser UAT: `unknown`
- Confidence: `low`

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/overview.md`
- Document / heading: Community channel overview / Architecture
- Browser UAT: `auto`
- Confidence: `low`
- Summary: A community channel has the following structure:

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/overview.md`
- Document / heading: Community channel overview / Channel classes
- Browser UAT: `unknown`
- Confidence: `low`

### `NCDefault`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/overview.md`
- Document / heading: Community channel overview / Architecture
- Browser UAT: `auto`
- Confidence: `low`
- Summary: A community channel has the following structure:

### `NCDefault`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/private-channel-about.md`
- Document / heading: Private subchannel overview / How private subchannels work
- Browser UAT: `unknown`
- Confidence: `low`
- Summary: Community subchannels can be either **public** or **private**:

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/recall-message.md`
- Document / heading: Delete a message (recall) / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use `channel.deleteMessageForAll(message)`, passing the `Message` object:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: recallCode } = await channel.deleteMessageForAll(page.data[0]);
  if (recallCode === 0) {
    console.log('Message recalled');
  } else {
    console.log('Recall failed. Code:', recallCode);
  }
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/recall-message.md`
- Document / heading: Delete a message (recall) / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use `channel.deleteMessageForAll(message)`, passing the `Message` object:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: recallCode } = await channel.deleteMessageForAll(page.data[0]);
  if (recallCode === 0) {
    console.log('Message recalled');
  } else {
    console.log('Recall failed. Code:', recallCode);
  }
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/recall-message.md`
- Document / heading: Delete a message (recall) / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use `channel.deleteMessageForAll(message)`, passing the `Message` object:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: recallCode } = await channel.deleteMessageForAll(page.data[0]);
  if (recallCode === 0) {
    console.log('Message recalled');
  } else {
    console.log('Recall failed. Code:', recallCode);
  }
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/recall-message.md`
- Document / heading: Delete a message (recall) / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use `channel.deleteMessageForAll(message)`, passing the `Message` object:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: recallCode } = await channel.deleteMessageForAll(page.data[0]);
  if (recallCode === 0) {
    console.log('Message recalled');
  } else {
    console.log('Recall failed. Code:', recallCode);
  }
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/recall-message.md`
- Document / heading: Delete a message (recall) / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use `channel.deleteMessageForAll(message)`, passing the `Message` object:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: recallCode } = await channel.deleteMessageForAll(page.data[0]);
  if (recallCode === 0) {
    console.log('Message recalled');
  } else {
    console.log('Recall failed. Code:', recallCode);
  }
}
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/recall-message.md`
- Document / heading: Delete a message (recall) / Handle deletion notifications
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When a message is deleted, all connected users receive a notification:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('community-recall-handler', new MessageHandler({
  onMessageDeleted({ messages }): void {
    messages.forEach((msg) => {
      console.log('Message recalled:', msg.messageId);
    });
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/recall-message.md`
- Document / heading: Delete a message (recall) / Handle deletion notifications
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When a message is deleted, all connected users receive a notification:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('community-recall-handler', new MessageHandler({
  onMessageDeleted({ messages }): void {
    messages.forEach((msg) => {
      console.log('Message recalled:', msg.messageId);
    });
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/recall-message.md`
- Document / heading: Delete a message (recall) / Handle deletion notifications
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When a message is deleted, all connected users receive a notification:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('community-recall-handler', new MessageHandler({
  onMessageDeleted({ messages }): void {
    messages.forEach((msg) => {
      console.log('Message recalled:', msg.messageId);
    });
  },
}));
```

### `channel.deleteMessageForAll`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/recall-message.md`
- Document / heading: Delete a message (recall) / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use `channel.deleteMessageForAll(message)`, passing the `Message` object:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: recallCode } = await channel.deleteMessageForAll(page.data[0]);
  if (recallCode === 0) {
    console.log('Message recalled');
  } else {
    console.log('Recall failed. Code:', recallCode);
  }
}
```

### `messages.forEach`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/recall-message.md`
- Document / heading: Delete a message (recall) / Handle deletion notifications
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When a message is deleted, all connected users receive a notification:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('community-recall-handler', new MessageHandler({
  onMessageDeleted({ messages }): void {
    messages.forEach((msg) => {
      console.log('Message recalled:', msg.messageId);
    });
  },
}));
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/recall-message.md`
- Document / heading: Delete a message (recall) / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use `channel.deleteMessageForAll(message)`, passing the `Message` object:

Example excerpt:

```ts
import { CommunitySubChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');

// First retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: recallCode } = await channel.deleteMessageForAll(page.data[0]);
  if (recallCode === 0) {
    console.log('Message recalled');
  } else {
    console.log('Recall failed. Code:', recallCode);
  }
}
```

### `NCDefault`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/service-config.md`
- Document / heading: Community channel service configuration / Limits
- Browser UAT: `unknown`
- Confidence: `low`

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/sync-read-status.md`
- Document / heading: Sync read status across devices / Listen for read status sync events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `ChannelHandler` to receive community channel status sync completion:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('read-sync-handler', new ChannelHandler({
  onCommunityChannelsSyncCompleted() {
    // Called when community channel status (including read status) finishes syncing
    console.log('Community channels sync completed');
  },
  onChannelStatusSyncCompleted({ code }) {
    // Called when general channel status data sync completes
    console.log('Channel status sync completed. Code:', code);
  },
}));
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/sync-read-status.md`
- Document / heading: Sync read status across devices / Clear unread count (triggers sync)
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');
const { code } = await channel.clearUnreadCount();
if (code === 0) {
  console.log('Read status synced');
}
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/sync-read-status.md`
- Document / heading: Sync read status across devices / Listen for read status sync events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `ChannelHandler` to receive community channel status sync completion:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('read-sync-handler', new ChannelHandler({
  onCommunityChannelsSyncCompleted() {
    // Called when community channel status (including read status) finishes syncing
    console.log('Community channels sync completed');
  },
  onChannelStatusSyncCompleted({ code }) {
    // Called when general channel status data sync completes
    console.log('Channel status sync completed. Code:', code);
  },
}));
```

### `NCEngine.addChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/sync-read-status.md`
- Document / heading: Sync read status across devices / Listen for read status sync events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `ChannelHandler` to receive community channel status sync completion:

Example excerpt:

```ts
import { NCEngine, ChannelHandler } from '@nexconn/chat';

NCEngine.addChannelHandler('read-sync-handler', new ChannelHandler({
  onCommunityChannelsSyncCompleted() {
    // Called when community channel status (including read status) finishes syncing
    console.log('Community channels sync completed');
  },
  onChannelStatusSyncCompleted({ code }) {
    // Called when general channel status data sync completes
    console.log('Channel status sync completed. Code:', code);
  },
}));
```

### `channel.clearUnreadCount`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `community-channel/sync-read-status.md`
- Document / heading: Sync read status across devices / Clear unread count (triggers sync)
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { CommunitySubChannel } from '@nexconn/chat';

const channel = new CommunitySubChannel('<communityId>', '<subChannelId>');
const { code } = await channel.clearUnreadCount();
if (code === 0) {
  console.log('Read status synced');
}
```

### `NCDefault`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `community-channel/user-group-about.md`
- Document / heading: User groups / How user groups work
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Your **app server** creates user groups through the Server API. Each community can have up to **50** user groups, with up to **100** members per group. A single user can belong to multiple groups.

## connection

### `NCEngine.connect`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `connection/connect.md`
- Document / heading: Connect / Connect to the server
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Call `NCEngine.connect` with the user's access token. You only need to call `connect` once per app lifecycle — the SDK handles reconnection automatically.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `token` | `string` | Yes | The user's access token obtained from the Server API |

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `isOk` | `boolean` | Whether the connection succeeded. Equivalent to `code === 0`. |
| `code` | `number` | Status code. `0` means success. |
| `data` | `ConnectResult \| undefined` | Returned data when the connection succeeds. |

Example excerpt:

```ts
NCEngine.connect({ token: '<Your-Token>' }).then((res) => {
  if (res.isOk) {
    console.log('Connected. User ID:', res.data.userId);
  } else {
    console.warn('Connection failed. Code:', res.code, res.msg);
  }
});
```

### `NCEngine.disconnect`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `connection/disconnect.md`
- Document / heading: Disconnect / Disconnect from the server
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Call `NCEngine.disconnect(disablePush?)` to close the connection. After disconnecting, the user cannot send or receive messages, fetch remote messages, or retrieve channel lists.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `disablePush` | `boolean` | No | Whether to stop receiving push notifications for the current user session after disconnecting. |

Return value:

| Value | Type | Description |
|:---|:---|:---|
| `Promise<void>` | `Promise<void>` | Resolves when the SDK finishes disconnecting the current session. |

Example excerpt:

```ts
await NCEngine.disconnect();
console.log('Disconnected');
```

### `ConnectionStatus`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `connection/listener.md`
- Document / heading: Monitor connection status / ConnectionStatusChangedEvent` fields
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: `ConnectionStatusHandler` exposes a single callback, **`onConnectionStatusChanged`**, whose argument has the shape `{ status, code? }`:

### `ConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `connection/listener.md`
- Document / heading: Monitor connection status / Add a connection status listener
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use `NCEngine.addConnectionStatusHandler` to listen for connection status changes.

Example excerpt:

```ts
import { NCEngine, ConnectionStatusHandler } from '@nexconn/chat';

NCEngine.addConnectionStatusHandler('my-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status:', status, 'code:', code);
  },
}));
```

### `ConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `connection/listener.md`
- Document / heading: Monitor connection status / ConnectionStatusChangedEvent` fields
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: `ConnectionStatusHandler` exposes a single callback, **`onConnectionStatusChanged`**, whose argument has the shape `{ status, code? }`:

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `connection/listener.md`
- Document / heading: Monitor connection status / Add a connection status listener
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use `NCEngine.addConnectionStatusHandler` to listen for connection status changes.

Example excerpt:

```ts
import { NCEngine, ConnectionStatusHandler } from '@nexconn/chat';

NCEngine.addConnectionStatusHandler('my-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status:', status, 'code:', code);
  },
}));
```

### `NCEngine.addConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `connection/listener.md`
- Document / heading: Monitor connection status / Add a connection status listener
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use `NCEngine.addConnectionStatusHandler` to listen for connection status changes.

Example excerpt:

```ts
import { NCEngine, ConnectionStatusHandler } from '@nexconn/chat';

NCEngine.addConnectionStatusHandler('my-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status:', status, 'code:', code);
  },
}));
```

### `NCEngine.removeConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `connection/listener.md`
- Document / heading: Monitor connection status / Remove a connection status listener
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
NCEngine.removeConnectionStatusHandler('my-handler');
```

### `onConnectionStatusChanged`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `connection/listener.md`
- Document / heading: Monitor connection status / ConnectionStatusChangedEvent` fields
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: `ConnectionStatusHandler` exposes a single callback, **`onConnectionStatusChanged`**, whose argument has the shape `{ status, code? }`:

### `KICKED_OFFLINE_BY_OTHER_CLIENT`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `connection/reconnect-kick.md`
- Document / heading: Reconnection and device conflict / Multi-device conflict (kick)
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: If the same user connects from another device (and the app's multi-device policy does not allow concurrent sessions), the SDK receives a `KICKED_OFFLINE_BY_OTHER_CLIENT` status. In this case:

## core

### `CommunityChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `import.md`
- Document / heading: Import the SDK / Import the SDK
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      DirectChannel,
      GroupChannel,
      OpenChannel,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
    } from '@nexconn/chat';
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `import.md`
- Document / heading: Import the SDK / Import the SDK
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      DirectChannel,
      GroupChannel,
      OpenChannel,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
    } from '@nexconn/chat';
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `import.md`
- Document / heading: Import the SDK / Import the SDK
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      DirectChannel,
      GroupChannel,
      OpenChannel,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
    } from '@nexconn/chat';
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `import.md`
- Document / heading: Import the SDK / Import the SDK
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      DirectChannel,
      GroupChannel,
      OpenChannel,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
    } from '@nexconn/chat';
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `import.md`
- Document / heading: Import the SDK / Import the SDK
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      DirectChannel,
      GroupChannel,
      OpenChannel,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
    } from '@nexconn/chat';
```

### `MessageType`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `import.md`
- Document / heading: Import the SDK / Import the SDK
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      DirectChannel,
      GroupChannel,
      OpenChannel,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
    } from '@nexconn/chat';
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `import.md`
- Document / heading: Import the SDK / Import the SDK
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      DirectChannel,
      GroupChannel,
      OpenChannel,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
    } from '@nexconn/chat';
```

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `import.md`
- Document / heading: Import the SDK / Import the SDK
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      DirectChannel,
      GroupChannel,
      OpenChannel,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
    } from '@nexconn/chat';
```

### `TextMessageContent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `import.md`
- Document / heading: Import the SDK / Import the SDK
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
      NCEngine,
      DirectChannel,
      GroupChannel,
      OpenChannel,
      CommunityChannel,
      CommunitySubChannel,
      MessageType,
      TextMessageContent,
      Message,
    } from '@nexconn/chat';
```

### `AreaCode`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `init.md`
- Document / heading: Initialize / Configuration options
- Browser UAT: `unknown`
- Confidence: `low`
- Summary: You can pass additional configuration options during initialization:

### `AreaCode`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `init.md`
- Document / heading: Initialize / Example with a specific data center
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, AreaCode, LogLevel } from '@nexconn/chat';

NCEngine.initialize({
  appKey: '<Your-App-Key>',
  areaCode: AreaCode.NA,
  logLevel: LogLevel.WARN,
});
```

### `AreaCode.BJ`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `init.md`
- Document / heading: Initialize / AreaCode` values
- Browser UAT: `unknown`
- Confidence: `low`

### `AreaCode.NA`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `init.md`
- Document / heading: Initialize / AreaCode` values
- Browser UAT: `unknown`
- Confidence: `low`

### `AreaCode.OM`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `init.md`
- Document / heading: Initialize / AreaCode` values
- Browser UAT: `unknown`
- Confidence: `low`

### `AreaCode.SA`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `init.md`
- Document / heading: Initialize / AreaCode` values
- Browser UAT: `unknown`
- Confidence: `low`

### `AreaCode.SG`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `init.md`
- Document / heading: Initialize / Configuration options
- Browser UAT: `unknown`
- Confidence: `low`
- Summary: You can pass additional configuration options during initialization:

### `AreaCode.SG`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `init.md`
- Document / heading: Initialize / AreaCode` values
- Browser UAT: `unknown`
- Confidence: `low`

### `LogLevel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `init.md`
- Document / heading: Initialize / Configuration options
- Browser UAT: `unknown`
- Confidence: `low`
- Summary: You can pass additional configuration options during initialization:

### `LogLevel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `init.md`
- Document / heading: Initialize / Example with a specific data center
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, AreaCode, LogLevel } from '@nexconn/chat';

NCEngine.initialize({
  appKey: '<Your-App-Key>',
  areaCode: AreaCode.NA,
  logLevel: LogLevel.WARN,
});
```

### `LogLevel.WARN`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `init.md`
- Document / heading: Initialize / Configuration options
- Browser UAT: `unknown`
- Confidence: `low`
- Summary: You can pass additional configuration options during initialization:

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `init.md`
- Document / heading: Initialize / Initialize the SDK
- Browser UAT: `auto`
- Confidence: `medium`

Return value:

| Value | Type | Description |
|:---|:---|:---|
| `void` | `void` | The SDK is initialized synchronously. |

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

NCEngine.initialize({ appKey: '<Your-App-Key>' });
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `init.md`
- Document / heading: Initialize / Example with a specific data center
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, AreaCode, LogLevel } from '@nexconn/chat';

NCEngine.initialize({
  appKey: '<Your-App-Key>',
  areaCode: AreaCode.NA,
  logLevel: LogLevel.WARN,
});
```

### `NCEngine.initialize`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `init.md`
- Document / heading: Initialize / Initialize the SDK
- Browser UAT: `auto`
- Confidence: `medium`

Return value:

| Value | Type | Description |
|:---|:---|:---|
| `void` | `void` | The SDK is initialized synchronously. |

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

NCEngine.initialize({ appKey: '<Your-App-Key>' });
```

### `NCEngine.initialize`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `init.md`
- Document / heading: Initialize / Example with a specific data center
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, AreaCode, LogLevel } from '@nexconn/chat';

NCEngine.initialize({
  appKey: '<Your-App-Key>',
  areaCode: AreaCode.NA,
  logLevel: LogLevel.WARN,
});
```

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `ChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Register handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Pass a unique string ID and a handler instance to each registration call. The ID lets you remove the handler later without affecting others registered to the same event domain.

Example excerpt:

```ts
import {
  NCEngine,
  ConnectionStatusHandler,
  MessageHandler,
  ChannelHandler,
  UserHandler,
} from '@nexconn/chat';

// Connection status
NCEngine.addConnectionStatusHandler('my-conn-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status changed:', status)
  }
}));

// Message events
NCEngine.addMessageHandler('my-msg-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('New messages:', messages);
  },
  onMessageDeleted({ messages }) {
    console.log('Messages recalled:', messages);
  },
  onMessageBlocked({ info }) {
    console.log('Message blocked:', info);
  },
  onMessageReceiptResponse({ responses }) {
    console.log('Read receipts:', responses);
  },
  onMessageMetadataUpdated(event) {
    console.log('Message metadata updated:', event);
  },
  onMessageMetadataDeleted(event) {
    console.log('Message metadata deleted:', event);
  },
  onOfflineMessageSyncCompleted() {
    console.log('Offline message sync completed');
  },
}));

// Channel events
NCEngine.addChannelHandler('my-channel-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('Typing status changed in channel:', channelIdentifier, userTypingStatus);
  },
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin changed:', channelIdentifier, isPinned);
  },
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('DND level changed:', channelIdentifier, level);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Community subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('Community subchannel user kicked:', info);
  },
}));

// U
// ... truncated
```

### `ConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `ConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Register handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Pass a unique string ID and a handler instance to each registration call. The ID lets you remove the handler later without affecting others registered to the same event domain.

Example excerpt:

```ts
import {
  NCEngine,
  ConnectionStatusHandler,
  MessageHandler,
  ChannelHandler,
  UserHandler,
} from '@nexconn/chat';

// Connection status
NCEngine.addConnectionStatusHandler('my-conn-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status changed:', status)
  }
}));

// Message events
NCEngine.addMessageHandler('my-msg-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('New messages:', messages);
  },
  onMessageDeleted({ messages }) {
    console.log('Messages recalled:', messages);
  },
  onMessageBlocked({ info }) {
    console.log('Message blocked:', info);
  },
  onMessageReceiptResponse({ responses }) {
    console.log('Read receipts:', responses);
  },
  onMessageMetadataUpdated(event) {
    console.log('Message metadata updated:', event);
  },
  onMessageMetadataDeleted(event) {
    console.log('Message metadata deleted:', event);
  },
  onOfflineMessageSyncCompleted() {
    console.log('Offline message sync completed');
  },
}));

// Channel events
NCEngine.addChannelHandler('my-channel-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('Typing status changed in channel:', channelIdentifier, userTypingStatus);
  },
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin changed:', channelIdentifier, isPinned);
  },
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('DND level changed:', channelIdentifier, level);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Community subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('Community subchannel user kicked:', info);
  },
}));

// U
// ... truncated
```

### `GroupChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `GroupChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Group channel handlers
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `GroupChannelHandler` to receive group channel lifecycle and administration events:

Example excerpt:

```ts
import { NCEngine, GroupChannelHandler } from '@nexconn/chat';

NCEngine.addGroupChannelHandler('my-group-channel-handler', new GroupChannelHandler({
  onGroupOperation(event) {
    console.log('Group operation:', event);
  },
  onGroupApplicationEvent(event) {
    console.log('Group application event:', event);
  },
  onGroupInfoChanged(event) {
    console.log('Group info changed:', event);
  },
  onGroupMemberInfoChanged(event) {
    console.log('Group member info changed:', event);
  },
  onGroupFavoritesChangedSync(event) {
    console.log('Group favorites sync event:', event);
  },
}));
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Register handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Pass a unique string ID and a handler instance to each registration call. The ID lets you remove the handler later without affecting others registered to the same event domain.

Example excerpt:

```ts
import {
  NCEngine,
  ConnectionStatusHandler,
  MessageHandler,
  ChannelHandler,
  UserHandler,
} from '@nexconn/chat';

// Connection status
NCEngine.addConnectionStatusHandler('my-conn-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status changed:', status)
  }
}));

// Message events
NCEngine.addMessageHandler('my-msg-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('New messages:', messages);
  },
  onMessageDeleted({ messages }) {
    console.log('Messages recalled:', messages);
  },
  onMessageBlocked({ info }) {
    console.log('Message blocked:', info);
  },
  onMessageReceiptResponse({ responses }) {
    console.log('Read receipts:', responses);
  },
  onMessageMetadataUpdated(event) {
    console.log('Message metadata updated:', event);
  },
  onMessageMetadataDeleted(event) {
    console.log('Message metadata deleted:', event);
  },
  onOfflineMessageSyncCompleted() {
    console.log('Offline message sync completed');
  },
}));

// Channel events
NCEngine.addChannelHandler('my-channel-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('Typing status changed in channel:', channelIdentifier, userTypingStatus);
  },
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin changed:', channelIdentifier, isPinned);
  },
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('DND level changed:', channelIdentifier, level);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Community subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('Community subchannel user kicked:', info);
  },
}));

// U
// ... truncated
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Register handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Pass a unique string ID and a handler instance to each registration call. The ID lets you remove the handler later without affecting others registered to the same event domain.

Example excerpt:

```ts
import {
  NCEngine,
  ConnectionStatusHandler,
  MessageHandler,
  ChannelHandler,
  UserHandler,
} from '@nexconn/chat';

// Connection status
NCEngine.addConnectionStatusHandler('my-conn-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status changed:', status)
  }
}));

// Message events
NCEngine.addMessageHandler('my-msg-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('New messages:', messages);
  },
  onMessageDeleted({ messages }) {
    console.log('Messages recalled:', messages);
  },
  onMessageBlocked({ info }) {
    console.log('Message blocked:', info);
  },
  onMessageReceiptResponse({ responses }) {
    console.log('Read receipts:', responses);
  },
  onMessageMetadataUpdated(event) {
    console.log('Message metadata updated:', event);
  },
  onMessageMetadataDeleted(event) {
    console.log('Message metadata deleted:', event);
  },
  onOfflineMessageSyncCompleted() {
    console.log('Offline message sync completed');
  },
}));

// Channel events
NCEngine.addChannelHandler('my-channel-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('Typing status changed in channel:', channelIdentifier, userTypingStatus);
  },
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin changed:', channelIdentifier, isPinned);
  },
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('DND level changed:', channelIdentifier, level);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Community subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('Community subchannel user kicked:', info);
  },
}));

// U
// ... truncated
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Open channel handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Register an `OpenChannelHandler` to receive open channel-specific events:

Example excerpt:

```ts
import { NCEngine, OpenChannelHandler } from '@nexconn/chat';

NCEngine.addOpenChannelHandler('my-open-channel-handler', new OpenChannelHandler({
  onEntered({ channelId, response }) {
    console.log('Entered open channel:', channelId, response);
  },
  onExited({ channelId }) {
    console.log('Exited open channel:', channelId);
  },
  onMetadataChanged({ changeInfo }) {
    console.log('Open channel metadata changed:', changeInfo);
  },
  onParticipantChanged({ channelId, participantCount, actions }) {
    console.log('Open channel member joined or left:', channelId, participantCount, actions);
  },
  onParticipantBanned({ info }) {
    console.log('Open channel member banned or unbanned:', info);
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Translate handlers
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `TranslateHandler` to receive translation-related events:

Example excerpt:

```ts
import { NCEngine, TranslateHandler } from '@nexconn/chat';

NCEngine.addTranslateHandler('my-translate-handler', new TranslateHandler({
  onTranslationCompleted({ results }) {
    console.log('Translation completed:', results);
  },
  onTranslationLanguageChanged({ language }) {
    console.log('Translation language changed:', language);
  },
  onAutoTranslateStateChanged({ isEnabled }) {
    console.log('Auto translate state changed:', isEnabled);
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Tag handlers
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `TagHandler` to receive tag-related updates:

Example excerpt:

```ts
import { NCEngine, TagHandler } from '@nexconn/chat';

NCEngine.addTagHandler('my-tag-handler', new TagHandler({
  onTagChanged() {
    console.log('Tags changed');
  },
  onChannelTagChanged() {
    console.log('Channel tag assignments changed');
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / User settings handlers
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserSettingsHandler` to know when user settings sync completes:

Example excerpt:

```ts
import { NCEngine, UserSettingsHandler } from '@nexconn/chat';

NCEngine.addUserSettingsHandler('my-settings-handler', new UserSettingsHandler({
  onUserSettingsSyncCompleted({ code }) {
    console.log('User settings sync completed:', code);
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Group channel handlers
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `GroupChannelHandler` to receive group channel lifecycle and administration events:

Example excerpt:

```ts
import { NCEngine, GroupChannelHandler } from '@nexconn/chat';

NCEngine.addGroupChannelHandler('my-group-channel-handler', new GroupChannelHandler({
  onGroupOperation(event) {
    console.log('Group operation:', event);
  },
  onGroupApplicationEvent(event) {
    console.log('Group application event:', event);
  },
  onGroupInfoChanged(event) {
    console.log('Group info changed:', event);
  },
  onGroupMemberInfoChanged(event) {
    console.log('Group member info changed:', event);
  },
  onGroupFavoritesChangedSync(event) {
    console.log('Group favorites sync event:', event);
  },
}));
```

### `NCEngine.addChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `NCEngine.addChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Register handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Pass a unique string ID and a handler instance to each registration call. The ID lets you remove the handler later without affecting others registered to the same event domain.

Example excerpt:

```ts
import {
  NCEngine,
  ConnectionStatusHandler,
  MessageHandler,
  ChannelHandler,
  UserHandler,
} from '@nexconn/chat';

// Connection status
NCEngine.addConnectionStatusHandler('my-conn-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status changed:', status)
  }
}));

// Message events
NCEngine.addMessageHandler('my-msg-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('New messages:', messages);
  },
  onMessageDeleted({ messages }) {
    console.log('Messages recalled:', messages);
  },
  onMessageBlocked({ info }) {
    console.log('Message blocked:', info);
  },
  onMessageReceiptResponse({ responses }) {
    console.log('Read receipts:', responses);
  },
  onMessageMetadataUpdated(event) {
    console.log('Message metadata updated:', event);
  },
  onMessageMetadataDeleted(event) {
    console.log('Message metadata deleted:', event);
  },
  onOfflineMessageSyncCompleted() {
    console.log('Offline message sync completed');
  },
}));

// Channel events
NCEngine.addChannelHandler('my-channel-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('Typing status changed in channel:', channelIdentifier, userTypingStatus);
  },
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin changed:', channelIdentifier, isPinned);
  },
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('DND level changed:', channelIdentifier, level);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Community subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('Community subchannel user kicked:', info);
  },
}));

// U
// ... truncated
```

### `NCEngine.addConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `NCEngine.addConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Register handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Pass a unique string ID and a handler instance to each registration call. The ID lets you remove the handler later without affecting others registered to the same event domain.

Example excerpt:

```ts
import {
  NCEngine,
  ConnectionStatusHandler,
  MessageHandler,
  ChannelHandler,
  UserHandler,
} from '@nexconn/chat';

// Connection status
NCEngine.addConnectionStatusHandler('my-conn-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status changed:', status)
  }
}));

// Message events
NCEngine.addMessageHandler('my-msg-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('New messages:', messages);
  },
  onMessageDeleted({ messages }) {
    console.log('Messages recalled:', messages);
  },
  onMessageBlocked({ info }) {
    console.log('Message blocked:', info);
  },
  onMessageReceiptResponse({ responses }) {
    console.log('Read receipts:', responses);
  },
  onMessageMetadataUpdated(event) {
    console.log('Message metadata updated:', event);
  },
  onMessageMetadataDeleted(event) {
    console.log('Message metadata deleted:', event);
  },
  onOfflineMessageSyncCompleted() {
    console.log('Offline message sync completed');
  },
}));

// Channel events
NCEngine.addChannelHandler('my-channel-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('Typing status changed in channel:', channelIdentifier, userTypingStatus);
  },
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin changed:', channelIdentifier, isPinned);
  },
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('DND level changed:', channelIdentifier, level);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Community subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('Community subchannel user kicked:', info);
  },
}));

// U
// ... truncated
```

### `NCEngine.addGroupChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `NCEngine.addGroupChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Group channel handlers
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `GroupChannelHandler` to receive group channel lifecycle and administration events:

Example excerpt:

```ts
import { NCEngine, GroupChannelHandler } from '@nexconn/chat';

NCEngine.addGroupChannelHandler('my-group-channel-handler', new GroupChannelHandler({
  onGroupOperation(event) {
    console.log('Group operation:', event);
  },
  onGroupApplicationEvent(event) {
    console.log('Group application event:', event);
  },
  onGroupInfoChanged(event) {
    console.log('Group info changed:', event);
  },
  onGroupMemberInfoChanged(event) {
    console.log('Group member info changed:', event);
  },
  onGroupFavoritesChangedSync(event) {
    console.log('Group favorites sync event:', event);
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Register handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Pass a unique string ID and a handler instance to each registration call. The ID lets you remove the handler later without affecting others registered to the same event domain.

Example excerpt:

```ts
import {
  NCEngine,
  ConnectionStatusHandler,
  MessageHandler,
  ChannelHandler,
  UserHandler,
} from '@nexconn/chat';

// Connection status
NCEngine.addConnectionStatusHandler('my-conn-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status changed:', status)
  }
}));

// Message events
NCEngine.addMessageHandler('my-msg-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('New messages:', messages);
  },
  onMessageDeleted({ messages }) {
    console.log('Messages recalled:', messages);
  },
  onMessageBlocked({ info }) {
    console.log('Message blocked:', info);
  },
  onMessageReceiptResponse({ responses }) {
    console.log('Read receipts:', responses);
  },
  onMessageMetadataUpdated(event) {
    console.log('Message metadata updated:', event);
  },
  onMessageMetadataDeleted(event) {
    console.log('Message metadata deleted:', event);
  },
  onOfflineMessageSyncCompleted() {
    console.log('Offline message sync completed');
  },
}));

// Channel events
NCEngine.addChannelHandler('my-channel-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('Typing status changed in channel:', channelIdentifier, userTypingStatus);
  },
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin changed:', channelIdentifier, isPinned);
  },
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('DND level changed:', channelIdentifier, level);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Community subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('Community subchannel user kicked:', info);
  },
}));

// U
// ... truncated
```

### `NCEngine.addOpenChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `NCEngine.addOpenChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Open channel handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Register an `OpenChannelHandler` to receive open channel-specific events:

Example excerpt:

```ts
import { NCEngine, OpenChannelHandler } from '@nexconn/chat';

NCEngine.addOpenChannelHandler('my-open-channel-handler', new OpenChannelHandler({
  onEntered({ channelId, response }) {
    console.log('Entered open channel:', channelId, response);
  },
  onExited({ channelId }) {
    console.log('Exited open channel:', channelId);
  },
  onMetadataChanged({ changeInfo }) {
    console.log('Open channel metadata changed:', changeInfo);
  },
  onParticipantChanged({ channelId, participantCount, actions }) {
    console.log('Open channel member joined or left:', channelId, participantCount, actions);
  },
  onParticipantBanned({ info }) {
    console.log('Open channel member banned or unbanned:', info);
  },
}));
```

### `NCEngine.addTagHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `NCEngine.addTagHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Tag handlers
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `TagHandler` to receive tag-related updates:

Example excerpt:

```ts
import { NCEngine, TagHandler } from '@nexconn/chat';

NCEngine.addTagHandler('my-tag-handler', new TagHandler({
  onTagChanged() {
    console.log('Tags changed');
  },
  onChannelTagChanged() {
    console.log('Channel tag assignments changed');
  },
}));
```

### `NCEngine.addTranslateHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `NCEngine.addTranslateHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Translate handlers
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `TranslateHandler` to receive translation-related events:

Example excerpt:

```ts
import { NCEngine, TranslateHandler } from '@nexconn/chat';

NCEngine.addTranslateHandler('my-translate-handler', new TranslateHandler({
  onTranslationCompleted({ results }) {
    console.log('Translation completed:', results);
  },
  onTranslationLanguageChanged({ language }) {
    console.log('Translation language changed:', language);
  },
  onAutoTranslateStateChanged({ isEnabled }) {
    console.log('Auto translate state changed:', isEnabled);
  },
}));
```

### `NCEngine.addUserHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `NCEngine.addUserHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Register handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Pass a unique string ID and a handler instance to each registration call. The ID lets you remove the handler later without affecting others registered to the same event domain.

Example excerpt:

```ts
import {
  NCEngine,
  ConnectionStatusHandler,
  MessageHandler,
  ChannelHandler,
  UserHandler,
} from '@nexconn/chat';

// Connection status
NCEngine.addConnectionStatusHandler('my-conn-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status changed:', status)
  }
}));

// Message events
NCEngine.addMessageHandler('my-msg-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('New messages:', messages);
  },
  onMessageDeleted({ messages }) {
    console.log('Messages recalled:', messages);
  },
  onMessageBlocked({ info }) {
    console.log('Message blocked:', info);
  },
  onMessageReceiptResponse({ responses }) {
    console.log('Read receipts:', responses);
  },
  onMessageMetadataUpdated(event) {
    console.log('Message metadata updated:', event);
  },
  onMessageMetadataDeleted(event) {
    console.log('Message metadata deleted:', event);
  },
  onOfflineMessageSyncCompleted() {
    console.log('Offline message sync completed');
  },
}));

// Channel events
NCEngine.addChannelHandler('my-channel-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('Typing status changed in channel:', channelIdentifier, userTypingStatus);
  },
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin changed:', channelIdentifier, isPinned);
  },
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('DND level changed:', channelIdentifier, level);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Community subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('Community subchannel user kicked:', info);
  },
}));

// U
// ... truncated
```

### `NCEngine.addUserSettingsHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `NCEngine.addUserSettingsHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / User settings handlers
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserSettingsHandler` to know when user settings sync completes:

Example excerpt:

```ts
import { NCEngine, UserSettingsHandler } from '@nexconn/chat';

NCEngine.addUserSettingsHandler('my-settings-handler', new UserSettingsHandler({
  onUserSettingsSyncCompleted({ code }) {
    console.log('User settings sync completed:', code);
  },
}));
```

### `NCEngine.connect`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Recommended setup order
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: 1. Call `NCEngine.initialize()`. 2. Register all handlers. 3. Call `NCEngine.connect()`.

### `NCEngine.initialize`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Recommended setup order
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: 1. Call `NCEngine.initialize()`. 2. Register all handlers. 3. Call `NCEngine.connect()`.

### `NCEngine.removeChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Remove handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove a handler by its unique ID when it is no longer needed:

Example excerpt:

```ts
NCEngine.removeConnectionStatusHandler('my-conn-handler');
NCEngine.removeMessageHandler('my-msg-handler');
NCEngine.removeChannelHandler('my-channel-handler');
NCEngine.removeUserHandler('my-user-handler');
NCEngine.removeOpenChannelHandler('my-open-channel-handler');
NCEngine.removeTranslateHandler('my-translate-handler');
NCEngine.removeTagHandler('my-tag-handler');
NCEngine.removeUserSettingsHandler('my-settings-handler');
NCEngine.removeGroupChannelHandler('my-group-channel-handler');
```

### `NCEngine.removeConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Remove handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove a handler by its unique ID when it is no longer needed:

Example excerpt:

```ts
NCEngine.removeConnectionStatusHandler('my-conn-handler');
NCEngine.removeMessageHandler('my-msg-handler');
NCEngine.removeChannelHandler('my-channel-handler');
NCEngine.removeUserHandler('my-user-handler');
NCEngine.removeOpenChannelHandler('my-open-channel-handler');
NCEngine.removeTranslateHandler('my-translate-handler');
NCEngine.removeTagHandler('my-tag-handler');
NCEngine.removeUserSettingsHandler('my-settings-handler');
NCEngine.removeGroupChannelHandler('my-group-channel-handler');
```

### `NCEngine.removeGroupChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Remove handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove a handler by its unique ID when it is no longer needed:

Example excerpt:

```ts
NCEngine.removeConnectionStatusHandler('my-conn-handler');
NCEngine.removeMessageHandler('my-msg-handler');
NCEngine.removeChannelHandler('my-channel-handler');
NCEngine.removeUserHandler('my-user-handler');
NCEngine.removeOpenChannelHandler('my-open-channel-handler');
NCEngine.removeTranslateHandler('my-translate-handler');
NCEngine.removeTagHandler('my-tag-handler');
NCEngine.removeUserSettingsHandler('my-settings-handler');
NCEngine.removeGroupChannelHandler('my-group-channel-handler');
```

### `NCEngine.removeMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Remove handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove a handler by its unique ID when it is no longer needed:

Example excerpt:

```ts
NCEngine.removeConnectionStatusHandler('my-conn-handler');
NCEngine.removeMessageHandler('my-msg-handler');
NCEngine.removeChannelHandler('my-channel-handler');
NCEngine.removeUserHandler('my-user-handler');
NCEngine.removeOpenChannelHandler('my-open-channel-handler');
NCEngine.removeTranslateHandler('my-translate-handler');
NCEngine.removeTagHandler('my-tag-handler');
NCEngine.removeUserSettingsHandler('my-settings-handler');
NCEngine.removeGroupChannelHandler('my-group-channel-handler');
```

### `NCEngine.removeOpenChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Remove handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove a handler by its unique ID when it is no longer needed:

Example excerpt:

```ts
NCEngine.removeConnectionStatusHandler('my-conn-handler');
NCEngine.removeMessageHandler('my-msg-handler');
NCEngine.removeChannelHandler('my-channel-handler');
NCEngine.removeUserHandler('my-user-handler');
NCEngine.removeOpenChannelHandler('my-open-channel-handler');
NCEngine.removeTranslateHandler('my-translate-handler');
NCEngine.removeTagHandler('my-tag-handler');
NCEngine.removeUserSettingsHandler('my-settings-handler');
NCEngine.removeGroupChannelHandler('my-group-channel-handler');
```

### `NCEngine.removeTagHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Remove handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove a handler by its unique ID when it is no longer needed:

Example excerpt:

```ts
NCEngine.removeConnectionStatusHandler('my-conn-handler');
NCEngine.removeMessageHandler('my-msg-handler');
NCEngine.removeChannelHandler('my-channel-handler');
NCEngine.removeUserHandler('my-user-handler');
NCEngine.removeOpenChannelHandler('my-open-channel-handler');
NCEngine.removeTranslateHandler('my-translate-handler');
NCEngine.removeTagHandler('my-tag-handler');
NCEngine.removeUserSettingsHandler('my-settings-handler');
NCEngine.removeGroupChannelHandler('my-group-channel-handler');
```

### `NCEngine.removeTranslateHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Remove handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove a handler by its unique ID when it is no longer needed:

Example excerpt:

```ts
NCEngine.removeConnectionStatusHandler('my-conn-handler');
NCEngine.removeMessageHandler('my-msg-handler');
NCEngine.removeChannelHandler('my-channel-handler');
NCEngine.removeUserHandler('my-user-handler');
NCEngine.removeOpenChannelHandler('my-open-channel-handler');
NCEngine.removeTranslateHandler('my-translate-handler');
NCEngine.removeTagHandler('my-tag-handler');
NCEngine.removeUserSettingsHandler('my-settings-handler');
NCEngine.removeGroupChannelHandler('my-group-channel-handler');
```

### `NCEngine.removeUserHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Remove handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove a handler by its unique ID when it is no longer needed:

Example excerpt:

```ts
NCEngine.removeConnectionStatusHandler('my-conn-handler');
NCEngine.removeMessageHandler('my-msg-handler');
NCEngine.removeChannelHandler('my-channel-handler');
NCEngine.removeUserHandler('my-user-handler');
NCEngine.removeOpenChannelHandler('my-open-channel-handler');
NCEngine.removeTranslateHandler('my-translate-handler');
NCEngine.removeTagHandler('my-tag-handler');
NCEngine.removeUserSettingsHandler('my-settings-handler');
NCEngine.removeGroupChannelHandler('my-group-channel-handler');
```

### `NCEngine.removeUserSettingsHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `listener.md`
- Document / heading: Event handlers / Remove handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove a handler by its unique ID when it is no longer needed:

Example excerpt:

```ts
NCEngine.removeConnectionStatusHandler('my-conn-handler');
NCEngine.removeMessageHandler('my-msg-handler');
NCEngine.removeChannelHandler('my-channel-handler');
NCEngine.removeUserHandler('my-user-handler');
NCEngine.removeOpenChannelHandler('my-open-channel-handler');
NCEngine.removeTranslateHandler('my-translate-handler');
NCEngine.removeTagHandler('my-tag-handler');
NCEngine.removeUserSettingsHandler('my-settings-handler');
NCEngine.removeGroupChannelHandler('my-group-channel-handler');
```

### `OpenChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `OpenChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Open channel handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Register an `OpenChannelHandler` to receive open channel-specific events:

Example excerpt:

```ts
import { NCEngine, OpenChannelHandler } from '@nexconn/chat';

NCEngine.addOpenChannelHandler('my-open-channel-handler', new OpenChannelHandler({
  onEntered({ channelId, response }) {
    console.log('Entered open channel:', channelId, response);
  },
  onExited({ channelId }) {
    console.log('Exited open channel:', channelId);
  },
  onMetadataChanged({ changeInfo }) {
    console.log('Open channel metadata changed:', changeInfo);
  },
  onParticipantChanged({ channelId, participantCount, actions }) {
    console.log('Open channel member joined or left:', channelId, participantCount, actions);
  },
  onParticipantBanned({ info }) {
    console.log('Open channel member banned or unbanned:', info);
  },
}));
```

### `TagHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `TagHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Tag handlers
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `TagHandler` to receive tag-related updates:

Example excerpt:

```ts
import { NCEngine, TagHandler } from '@nexconn/chat';

NCEngine.addTagHandler('my-tag-handler', new TagHandler({
  onTagChanged() {
    console.log('Tags changed');
  },
  onChannelTagChanged() {
    console.log('Channel tag assignments changed');
  },
}));
```

### `TranslateHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `TranslateHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Translate handlers
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `TranslateHandler` to receive translation-related events:

Example excerpt:

```ts
import { NCEngine, TranslateHandler } from '@nexconn/chat';

NCEngine.addTranslateHandler('my-translate-handler', new TranslateHandler({
  onTranslationCompleted({ results }) {
    console.log('Translation completed:', results);
  },
  onTranslationLanguageChanged({ language }) {
    console.log('Translation language changed:', language);
  },
  onAutoTranslateStateChanged({ isEnabled }) {
    console.log('Auto translate state changed:', isEnabled);
  },
}));
```

### `UserHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `UserHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Register handlers
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Pass a unique string ID and a handler instance to each registration call. The ID lets you remove the handler later without affecting others registered to the same event domain.

Example excerpt:

```ts
import {
  NCEngine,
  ConnectionStatusHandler,
  MessageHandler,
  ChannelHandler,
  UserHandler,
} from '@nexconn/chat';

// Connection status
NCEngine.addConnectionStatusHandler('my-conn-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status changed:', status)
  }
}));

// Message events
NCEngine.addMessageHandler('my-msg-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('New messages:', messages);
  },
  onMessageDeleted({ messages }) {
    console.log('Messages recalled:', messages);
  },
  onMessageBlocked({ info }) {
    console.log('Message blocked:', info);
  },
  onMessageReceiptResponse({ responses }) {
    console.log('Read receipts:', responses);
  },
  onMessageMetadataUpdated(event) {
    console.log('Message metadata updated:', event);
  },
  onMessageMetadataDeleted(event) {
    console.log('Message metadata deleted:', event);
  },
  onOfflineMessageSyncCompleted() {
    console.log('Offline message sync completed');
  },
}));

// Channel events
NCEngine.addChannelHandler('my-channel-handler', new ChannelHandler({
  onTypingStatusChanged({ channelIdentifier, userTypingStatus }) {
    console.log('Typing status changed in channel:', channelIdentifier, userTypingStatus);
  },
  onChannelPinnedSync({ channelIdentifier, isPinned }) {
    console.log('Channel pin changed:', channelIdentifier, isPinned);
  },
  onChannelNoDisturbLevelSync({ channelIdentifier, level }) {
    console.log('DND level changed:', channelIdentifier, level);
  },
  onCommunitySubChannelDeleted({ info }) {
    console.log('Community subchannel deleted:', info);
  },
  onCommunitySubChannelUserKicked({ info }) {
    console.log('Community subchannel user kicked:', info);
  },
}));

// U
// ... truncated
```

### `UserSettingsHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / Handler types
- Browser UAT: `requires-auth`
- Confidence: `low`
- Summary: Each handler type covers a specific domain of events:

### `UserSettingsHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `listener.md`
- Document / heading: Event handlers / User settings handlers
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserSettingsHandler` to know when user settings sync completes:

Example excerpt:

```ts
import { NCEngine, UserSettingsHandler } from '@nexconn/chat';

NCEngine.addUserSettingsHandler('my-settings-handler', new UserSettingsHandler({
  onUserSettingsSyncCompleted({ code }) {
    console.log('User settings sync completed:', code);
  },
}));
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get the channel list
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The Nexconn Chat SDK uses different classes for different channel types:

Example excerpt:

```ts
import { BaseChannel, BaseChannel as BC } from '@nexconn/chat';

// Get the channel list (paginated)
const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channelList } = await query.loadNextPage();
if (code === 0) {
  console.log('Channel list:', channelList);
} else {
  console.log('Failed to get channel list. Code:', code);
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Example: Get remote messages from a direct channel with user `2`.

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const channel = new DirectChannel('2');

// Paginated fetch of remote messages
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Start timestamp — fetches messages before this time
  pageSize: 20,          // Number of messages per page (valid range: 1–100)
  isAscending: false,    // false: descending (newest first), true: ascending
});
const { code, data } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `BaseChannel.createChannelsQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get the channel list
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The Nexconn Chat SDK uses different classes for different channel types:

Example excerpt:

```ts
import { BaseChannel, BaseChannel as BC } from '@nexconn/chat';

// Get the channel list (paginated)
const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channelList } = await query.loadNextPage();
if (code === 0) {
  console.log('Channel list:', channelList);
} else {
  console.log('Failed to get channel list. Code:', code);
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Example: Get remote messages from a direct channel with user `2`.

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const channel = new DirectChannel('2');

// Paginated fetch of remote messages
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Start timestamp — fetches messages before this time
  pageSize: 20,          // Number of messages per page (valid range: 1–100)
  isAscending: false,    // false: descending (newest first), true: ascending
});
const { code, data } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `CommunityChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get the channel list
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The Nexconn Chat SDK uses different classes for different channel types:

Example excerpt:

```ts
import { BaseChannel, BaseChannel as BC } from '@nexconn/chat';

// Get the channel list (paginated)
const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channelList } = await query.loadNextPage();
if (code === 0) {
  console.log('Channel list:', channelList);
} else {
  console.log('Failed to get channel list. Code:', code);
}
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get the channel list
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The Nexconn Chat SDK uses different classes for different channel types:

Example excerpt:

```ts
import { BaseChannel, BaseChannel as BC } from '@nexconn/chat';

// Get the channel list (paginated)
const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channelList } = await query.loadNextPage();
if (code === 0) {
  console.log('Channel list:', channelList);
} else {
  console.log('Failed to get channel list. Code:', code);
}
```

### `ConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
  NCEngine,
  DirectChannel,
  SendTextMessageParams,
  ConnectionStatusHandler,
  MessageHandler,
} from '@nexconn/chat';
```

### `ConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Set up listeners
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After initialization, add event listeners to receive real-time notifications from the SDK.

Example excerpt:

```ts
import { NCEngine, ConnectionStatusHandler, MessageHandler } from '@nexconn/chat';

// Connection status listener
NCEngine.addConnectionStatusHandler('my-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status:', status, 'code:', code);
  },
}));

// Message listener
NCEngine.addMessageHandler('my-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('Messages received:', messages);
  },
}));
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Example: Get remote messages from a direct channel with user `2`.

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const channel = new DirectChannel('2');

// Paginated fetch of remote messages
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Start timestamp — fetches messages before this time
  pageSize: 20,          // Number of messages per page (valid range: 1–100)
  isAscending: false,    // false: descending (newest first), true: ascending
});
const { code, data } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
  NCEngine,
  DirectChannel,
  SendTextMessageParams,
  ConnectionStatusHandler,
  MessageHandler,
} from '@nexconn/chat';
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get the channel list
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The Nexconn Chat SDK uses different classes for different channel types:

Example excerpt:

```ts
import { BaseChannel, BaseChannel as BC } from '@nexconn/chat';

// Get the channel list (paginated)
const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channelList } = await query.loadNextPage();
if (code === 0) {
  console.log('Channel list:', channelList);
} else {
  console.log('Failed to get channel list. Code:', code);
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Send a message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Send a text message to a user with userId `2`. Besides text messages, you can also send images, files, voice messages, and more. See [Message types](./message/send.md#types).

Example excerpt:

```ts
import { DirectChannel, SendTextMessageParams } from '@nexconn/chat';

// Create a direct channel instance (targetId is the other user's ID)
const channel = new DirectChannel('2');

// Send a text message
const params = new SendTextMessageParams({ text: 'Hello, Nexconn!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Example: Get remote messages from a direct channel with user `2`.

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const channel = new DirectChannel('2');

// Paginated fetch of remote messages
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Start timestamp — fetches messages before this time
  pageSize: 20,          // Number of messages per page (valid range: 1–100)
  isAscending: false,    // false: descending (newest first), true: ascending
});
const { code, data } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get the channel list
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The Nexconn Chat SDK uses different classes for different channel types:

Example excerpt:

```ts
import { BaseChannel, BaseChannel as BC } from '@nexconn/chat';

// Get the channel list (paginated)
const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channelList } = await query.loadNextPage();
if (code === 0) {
  console.log('Channel list:', channelList);
} else {
  console.log('Failed to get channel list. Code:', code);
}
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
  NCEngine,
  DirectChannel,
  SendTextMessageParams,
  ConnectionStatusHandler,
  MessageHandler,
} from '@nexconn/chat';
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Set up listeners
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After initialization, add event listeners to receive real-time notifications from the SDK.

Example excerpt:

```ts
import { NCEngine, ConnectionStatusHandler, MessageHandler } from '@nexconn/chat';

// Connection status listener
NCEngine.addConnectionStatusHandler('my-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status:', status, 'code:', code);
  },
}));

// Message listener
NCEngine.addMessageHandler('my-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('Messages received:', messages);
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
  NCEngine,
  DirectChannel,
  SendTextMessageParams,
  ConnectionStatusHandler,
  MessageHandler,
} from '@nexconn/chat';
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Initialize
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Before using any Chat SDK features, you **must call the initialization method exactly once** during the entire app lifecycle.

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

// Initialize — call this only once
NCEngine.initialize({ appKey: '<Your-App-Key>' });
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Set up listeners
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After initialization, add event listeners to receive real-time notifications from the SDK.

Example excerpt:

```ts
import { NCEngine, ConnectionStatusHandler, MessageHandler } from '@nexconn/chat';

// Connection status listener
NCEngine.addConnectionStatusHandler('my-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status:', status, 'code:', code);
  },
}));

// Message listener
NCEngine.addMessageHandler('my-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('Messages received:', messages);
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Connect to the chat server
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: 1. To send and receive messages, you first need a registered user. In production, your app server should call the Server API to obtain an access token. See [User registration](https://docs.nexconn.ai/platform-chat-api/user/register). For quick testing, use the [Get Token](https://console.nexconn.ai/agile/formwork/imServerApi/index#0_1) API in the Console's API debugging page to get an access token for a user with user ID `1`. The response looks like this:

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

NCEngine.connect({ token: '<Your-Token>' }).then(res => {
  if (res.code === 0) {
    console.log('Connected. Current user ID:', res.data?.userId);
  } else {
    console.warn('Connection failed. Code:', res.code);
  }
});
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Disconnect
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

await NCEngine.disconnect();
console.log('Disconnected');
```

### `NCEngine.addConnectionStatusHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `quickstart.md`
- Document / heading: Send your first message / Set up listeners
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After initialization, add event listeners to receive real-time notifications from the SDK.

Example excerpt:

```ts
import { NCEngine, ConnectionStatusHandler, MessageHandler } from '@nexconn/chat';

// Connection status listener
NCEngine.addConnectionStatusHandler('my-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status:', status, 'code:', code);
  },
}));

// Message listener
NCEngine.addMessageHandler('my-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('Messages received:', messages);
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `quickstart.md`
- Document / heading: Send your first message / Set up listeners
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After initialization, add event listeners to receive real-time notifications from the SDK.

Example excerpt:

```ts
import { NCEngine, ConnectionStatusHandler, MessageHandler } from '@nexconn/chat';

// Connection status listener
NCEngine.addConnectionStatusHandler('my-handler', new ConnectionStatusHandler({
  onConnectionStatusChanged({ status, code }) {
    console.log('Connection status:', status, 'code:', code);
  },
}));

// Message listener
NCEngine.addMessageHandler('my-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('Messages received:', messages);
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `quickstart.md`
- Document / heading: Send your first message / Receive messages
- Browser UAT: `manual`
- Confidence: `low`
- Summary: Incoming messages are delivered through the message listener registered with `NCEngine.addMessageHandler`. See the [Set up listeners](#listener) section above.

### `NCEngine.connect`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `quickstart.md`
- Document / heading: Send your first message / Connect to the chat server
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: 1. To send and receive messages, you first need a registered user. In production, your app server should call the Server API to obtain an access token. See [User registration](https://docs.nexconn.ai/platform-chat-api/user/register). For quick testing, use the [Get Token](https://console.nexconn.ai/agile/formwork/imServerApi/index#0_1) API in the Console's API debugging page to get an access token for a user with user ID `1`. The response looks like this:

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

NCEngine.connect({ token: '<Your-Token>' }).then(res => {
  if (res.code === 0) {
    console.log('Connected. Current user ID:', res.data?.userId);
  } else {
    console.warn('Connection failed. Code:', res.code);
  }
});
```

### `NCEngine.disconnect`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `quickstart.md`
- Document / heading: Send your first message / Disconnect
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

await NCEngine.disconnect();
console.log('Disconnected');
```

### `NCEngine.initialize`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `quickstart.md`
- Document / heading: Send your first message / Initialize
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Before using any Chat SDK features, you **must call the initialization method exactly once** during the entire app lifecycle.

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

// Initialize — call this only once
NCEngine.initialize({ appKey: '<Your-App-Key>' });
```

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get the channel list
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The Nexconn Chat SDK uses different classes for different channel types:

Example excerpt:

```ts
import { BaseChannel, BaseChannel as BC } from '@nexconn/chat';

// Get the channel list (paginated)
const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channelList } = await query.loadNextPage();
if (code === 0) {
  console.log('Channel list:', channelList);
} else {
  console.log('Failed to get channel list. Code:', code);
}
```

### `SendTextMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Import the SDK
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **NPM (recommended)**

Example excerpt:

```ts
import {
  NCEngine,
  DirectChannel,
  SendTextMessageParams,
  ConnectionStatusHandler,
  MessageHandler,
} from '@nexconn/chat';
```

### `SendTextMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `quickstart.md`
- Document / heading: Send your first message / Send a message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Send a text message to a user with userId `2`. Besides text messages, you can also send images, files, voice messages, and more. See [Message types](./message/send.md#types).

Example excerpt:

```ts
import { DirectChannel, SendTextMessageParams } from '@nexconn/chat';

// Create a direct channel instance (targetId is the other user's ID)
const channel = new DirectChannel('2');

// Send a text message
const params = new SendTextMessageParams({ text: 'Hello, Nexconn!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `channel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `quickstart.md`
- Document / heading: Send your first message / Send a message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Send a text message to a user with userId `2`. Besides text messages, you can also send images, files, voice messages, and more. See [Message types](./message/send.md#types).

Example excerpt:

```ts
import { DirectChannel, SendTextMessageParams } from '@nexconn/chat';

// Create a direct channel instance (targetId is the other user's ID)
const channel = new DirectChannel('2');

// Send a text message
const params = new SendTextMessageParams({ text: 'Hello, Nexconn!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get the channel list
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: The Nexconn Chat SDK uses different classes for different channel types:

Example excerpt:

```ts
import { BaseChannel, BaseChannel as BC } from '@nexconn/chat';

// Get the channel list (paginated)
const query = BaseChannel.createChannelsQuery({ pageSize: 20 });
const { code, data: channelList } = await query.loadNextPage();
if (code === 0) {
  console.log('Channel list:', channelList);
} else {
  console.log('Failed to get channel list. Code:', code);
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `quickstart.md`
- Document / heading: Send your first message / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Example: Get remote messages from a direct channel with user `2`.

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const channel = new DirectChannel('2');

// Paginated fetch of remote messages
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Start timestamp — fetches messages before this time
  pageSize: 20,          // Number of messages per page (valid range: 1–100)
  isAscending: false,    // false: descending (newest first), true: ascending
});
const { code, data } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `robot.md`
- Document / heading: Chatbot / Send a message to a chatbot
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Send a message to a chatbot the same way you send a message to any user — by creating a `DirectChannel` with the chatbot's user ID.

Example excerpt:

```ts
import { DirectChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<chatbot-user-id>');

const params = new SendTextMessageParams({ text: 'Hello, chatbot!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent to chatbot:', data);
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `robot.md`
- Document / heading: Chatbot / Receive chatbot responses
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Chatbot responses arrive through the standard message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('chatbot-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      console.log('Chatbot response:', msg);
    });
  },
}));
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `robot.md`
- Document / heading: Chatbot / Receive chatbot responses
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Chatbot responses arrive through the standard message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('chatbot-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      console.log('Chatbot response:', msg);
    });
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `robot.md`
- Document / heading: Chatbot / Receive chatbot responses
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Chatbot responses arrive through the standard message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('chatbot-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      console.log('Chatbot response:', msg);
    });
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `robot.md`
- Document / heading: Chatbot / Receive chatbot responses
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Chatbot responses arrive through the standard message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('chatbot-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      console.log('Chatbot response:', msg);
    });
  },
}));
```

### `SendTextMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `robot.md`
- Document / heading: Chatbot / Send a message to a chatbot
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Send a message to a chatbot the same way you send a message to any user — by creating a `DirectChannel` with the chatbot's user ID.

Example excerpt:

```ts
import { DirectChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<chatbot-user-id>');

const params = new SendTextMessageParams({ text: 'Hello, chatbot!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent to chatbot:', data);
}
```

### `channel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `robot.md`
- Document / heading: Chatbot / Send a message to a chatbot
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Send a message to a chatbot the same way you send a message to any user — by creating a `DirectChannel` with the chatbot's user ID.

Example excerpt:

```ts
import { DirectChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<chatbot-user-id>');

const params = new SendTextMessageParams({ text: 'Hello, chatbot!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent to chatbot:', data);
}
```

### `messages.forEach`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `robot.md`
- Document / heading: Chatbot / Receive chatbot responses
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Chatbot responses arrive through the standard message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('chatbot-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      console.log('Chatbot response:', msg);
    });
  },
}));
```

## group-channel

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/direct.md`
- Document / heading: Send targeted messages / Send a targeted message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use the `directedUserIds` field in `SendMessageParams` to specify recipients:

Parameters/options:

| Property | Type | Required | Description |
|:---|:---|:---|:---|
| `text` (constructor) | `TextMessageContent` | Yes | The message text content |
| `directedUserIds` | `string[]` | No | Array of user IDs who should receive the message. Set after construction. |

Example excerpt:

```ts
import { GroupChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

const params = new SendTextMessageParams({ text: 'This message is for selected members only' });
params.directedUserIds = ['user1', 'user2']; // Only these users receive the message
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Targeted message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `SendMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/direct.md`
- Document / heading: Send targeted messages / Send a targeted message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use the `directedUserIds` field in `SendMessageParams` to specify recipients:

Parameters/options:

| Property | Type | Required | Description |
|:---|:---|:---|:---|
| `text` (constructor) | `TextMessageContent` | Yes | The message text content |
| `directedUserIds` | `string[]` | No | Array of user IDs who should receive the message. Set after construction. |

Example excerpt:

```ts
import { GroupChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

const params = new SendTextMessageParams({ text: 'This message is for selected members only' });
params.directedUserIds = ['user1', 'user2']; // Only these users receive the message
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Targeted message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `SendTextMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/direct.md`
- Document / heading: Send targeted messages / Send a targeted message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use the `directedUserIds` field in `SendMessageParams` to specify recipients:

Parameters/options:

| Property | Type | Required | Description |
|:---|:---|:---|:---|
| `text` (constructor) | `TextMessageContent` | Yes | The message text content |
| `directedUserIds` | `string[]` | No | Array of user IDs who should receive the message. Set after construction. |

Example excerpt:

```ts
import { GroupChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

const params = new SendTextMessageParams({ text: 'This message is for selected members only' });
params.directedUserIds = ['user1', 'user2']; // Only these users receive the message
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Targeted message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `channel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/direct.md`
- Document / heading: Send targeted messages / Send a targeted message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use the `directedUserIds` field in `SendMessageParams` to specify recipients:

Parameters/options:

| Property | Type | Required | Description |
|:---|:---|:---|:---|
| `text` (constructor) | `TextMessageContent` | Yes | The message text content |
| `directedUserIds` | `string[]` | No | Array of user IDs who should receive the message. Set after construction. |

Example excerpt:

```ts
import { GroupChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

const params = new SendTextMessageParams({ text: 'This message is for selected members only' });
params.directedUserIds = ['user1', 'user2']; // Only these users receive the message
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Targeted message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/group-info.md`
- Document / heading: Get group info / Get joined groups info
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use `getJoinedGroups()` to retrieve the groups you've joined:

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const { code, data: groups } = await GroupChannel.getJoinedGroups();
if (code === 0) {
  console.log('Joined groups:', groups);
}
```

### `GroupChannel.getGroupsInfo`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-info.md`
- Document / heading: Get group info / Get joined groups info
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use `getJoinedGroups()` to retrieve the groups you've joined:

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const { code, data: groups } = await GroupChannel.getJoinedGroups();
if (code === 0) {
  console.log('Joined groups:', groups);
}
```

### `GroupChannel.getJoinedGroups`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-info.md`
- Document / heading: Get group info / Get joined groups info
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use `getJoinedGroups()` to retrieve the groups you've joined:

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const { code, data: groups } = await GroupChannel.getJoinedGroups();
if (code === 0) {
  console.log('Joined groups:', groups);
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/group-manage.md`
- Document / heading: Manage groups / Create a group
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const { code, data: channel } = await GroupChannel.createGroup({
  groupId: 'my-group-id',   // Optional; if omitted, server generates an ID
  groupName: 'My Group',
  inviteeUserIds: ['user1', 'user2', 'user3'],
  avatarUrl: 'https://example.com/portrait.jpg',
});
if (code === 0) {
  console.log('Group created:', channel);
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/group-manage.md`
- Document / heading: Manage groups / Dismiss a group
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Only the group owner can dismiss a group:

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.dismiss();
if (code === 0) {
  console.log('Group dismissed');
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/group-manage.md`
- Document / heading: Manage groups / Transfer group ownership
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Transfer the group owner role to another member:

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.transferOwner({
  newOwnerId: '<new-owner-user-id>',
});
if (code === 0) {
  console.log('Ownership transferred');
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/group-manage.md`
- Document / heading: Manage groups / Kick members from a group
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.kickMembers({
  userIds: ['user1', 'user2'],
});
if (code === 0) {
  console.log('Members kicked');
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/group-manage.md`
- Document / heading: Manage groups / Leave a group
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.leave();
if (code === 0) {
  console.log('Left group');
}
```

### `GroupChannel.createGroup`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-manage.md`
- Document / heading: Manage groups / Create a group
- Browser UAT: `auto`
- Confidence: `medium`

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const { code, data: channel } = await GroupChannel.createGroup({
  groupId: 'my-group-id',   // Optional; if omitted, server generates an ID
  groupName: 'My Group',
  inviteeUserIds: ['user1', 'user2', 'user3'],
  avatarUrl: 'https://example.com/portrait.jpg',
});
if (code === 0) {
  console.log('Group created:', channel);
}
```

### `channel.dismiss`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-manage.md`
- Document / heading: Manage groups / Dismiss a group
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Only the group owner can dismiss a group:

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.dismiss();
if (code === 0) {
  console.log('Group dismissed');
}
```

### `channel.kickMembers`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-manage.md`
- Document / heading: Manage groups / Kick members from a group
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.kickMembers({
  userIds: ['user1', 'user2'],
});
if (code === 0) {
  console.log('Members kicked');
}
```

### `channel.leave`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-manage.md`
- Document / heading: Manage groups / Leave a group
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.leave();
if (code === 0) {
  console.log('Left group');
}
```

### `channel.transferOwner`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-manage.md`
- Document / heading: Manage groups / Transfer group ownership
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Transfer the group owner role to another member:

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.transferOwner({
  newOwnerId: '<new-owner-user-id>',
});
if (code === 0) {
  console.log('Ownership transferred');
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/group-member-manager.md`
- Document / heading: Manage channel members / Get member info by user IDs
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Get detailed info for specific channel members by their user IDs:

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code, data: members } = await channel.getMembers(['user1', 'user2']);
if (code === 0) {
  console.log('Member info:', members);
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/group-member-manager.md`
- Document / heading: Manage channel members / Get members by role
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use a query to retrieve members by role with pagination:

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `data.data` | `IGroupMemberInfo[]` | Member info list for the current page |
| `data.totalCount` | `number` | Total number of members returned by the server for this query |

Example excerpt:

```ts
import { GroupChannel, GroupMemberRole } from '@nexconn/chat';

const query = GroupChannel.createGroupMembersByRoleQuery({
  groupId: '<group-id>',
  role: GroupMemberRole.NORMAL,
  pageSize: 20,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Members:', page.data);
  console.log('Total count:', page.totalCount);
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/group-member-manager.md`
- Document / heading: Manage channel members / Set member info
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Update a member's group-specific display name and extra info:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `userId` | `string` | Yes | Target member user ID |
| `nickname` | `string` | Yes | Group-specific nickname for the member |
| `extra` | `string` | No | Extra member info stored as a string |

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.setMemberInfo({
  userId: '<member-user-id>',
  nickname: 'New Nickname',
  extra: JSON.stringify({ title: 'Moderator' }),
});
if (code === 0) {
  console.log('Member info updated');
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/group-member-manager.md`
- Document / heading: Manage channel members / Add group managers
- Browser UAT: `unknown`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `userIds` | `string[]` | Yes | User IDs to promote to manager |

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.addAdmins(['user1', 'user2']);
if (code === 0) {
  console.log('Admin added');
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/group-member-manager.md`
- Document / heading: Manage channel members / Remove group managers
- Browser UAT: `unknown`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `userIds` | `string[]` | Yes | User IDs to demote from manager |

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.removeAdmins(['user1']);
if (code === 0) {
  console.log('Admin removed');
}
```

### `GroupChannel.createGroupMembersByRoleQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-member-manager.md`
- Document / heading: Manage channel members / Get members by role
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use a query to retrieve members by role with pagination:

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `data.data` | `IGroupMemberInfo[]` | Member info list for the current page |
| `data.totalCount` | `number` | Total number of members returned by the server for this query |

Example excerpt:

```ts
import { GroupChannel, GroupMemberRole } from '@nexconn/chat';

const query = GroupChannel.createGroupMembersByRoleQuery({
  groupId: '<group-id>',
  role: GroupMemberRole.NORMAL,
  pageSize: 20,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Members:', page.data);
  console.log('Total count:', page.totalCount);
}
```

### `GroupMemberRole`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/group-member-manager.md`
- Document / heading: Manage channel members / Get members by role
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use a query to retrieve members by role with pagination:

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `data.data` | `IGroupMemberInfo[]` | Member info list for the current page |
| `data.totalCount` | `number` | Total number of members returned by the server for this query |

Example excerpt:

```ts
import { GroupChannel, GroupMemberRole } from '@nexconn/chat';

const query = GroupChannel.createGroupMembersByRoleQuery({
  groupId: '<group-id>',
  role: GroupMemberRole.NORMAL,
  pageSize: 20,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Members:', page.data);
  console.log('Total count:', page.totalCount);
}
```

### `channel.addAdmins`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-member-manager.md`
- Document / heading: Manage channel members / Add group managers
- Browser UAT: `unknown`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `userIds` | `string[]` | Yes | User IDs to promote to manager |

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.addAdmins(['user1', 'user2']);
if (code === 0) {
  console.log('Admin added');
}
```

### `channel.getMembers`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-member-manager.md`
- Document / heading: Manage channel members / Get member info by user IDs
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Get detailed info for specific channel members by their user IDs:

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code, data: members } = await channel.getMembers(['user1', 'user2']);
if (code === 0) {
  console.log('Member info:', members);
}
```

### `channel.removeAdmins`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-member-manager.md`
- Document / heading: Manage channel members / Remove group managers
- Browser UAT: `unknown`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `userIds` | `string[]` | Yes | User IDs to demote from manager |

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.removeAdmins(['user1']);
if (code === 0) {
  console.log('Admin removed');
}
```

### `channel.setMemberInfo`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-member-manager.md`
- Document / heading: Manage channel members / Set member info
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Update a member's group-specific display name and extra info:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `userId` | `string` | Yes | Target member user ID |
| `nickname` | `string` | Yes | Group-specific nickname for the member |
| `extra` | `string` | No | Extra member info stored as a string |

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.setMemberInfo({
  userId: '<member-user-id>',
  nickname: 'New Nickname',
  extra: JSON.stringify({ title: 'Moderator' }),
});
if (code === 0) {
  console.log('Member info updated');
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/group-member-manager.md`
- Document / heading: Manage channel members / Get members by role
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use a query to retrieve members by role with pagination:

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `data.data` | `IGroupMemberInfo[]` | Member info list for the current page |
| `data.totalCount` | `number` | Total number of members returned by the server for this query |

Example excerpt:

```ts
import { GroupChannel, GroupMemberRole } from '@nexconn/chat';

const query = GroupChannel.createGroupMembersByRoleQuery({
  groupId: '<group-id>',
  role: GroupMemberRole.NORMAL,
  pageSize: 20,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Members:', page.data);
  console.log('Total count:', page.totalCount);
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/groupat.md`
- Document / heading: Send @mention messages / Send an @mention message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Set `mentionedInfo` in the message content to mark this as a mention message:

Example excerpt:

```ts
import { GroupChannel, SendTextMessageParams, MentionedType } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

// Put mention info inside the message content
const params = new SendTextMessageParams({
  text: '@user1 Check this out!',
  mentionedInfo: {
    type: MentionedType.USERS,  // Mention specific users
    userIdList: ['user1'],
  },
});
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('@mention message sent:', data);
}
```

### `MentionedType`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/groupat.md`
- Document / heading: Send @mention messages / Send an @mention message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Set `mentionedInfo` in the message content to mark this as a mention message:

Example excerpt:

```ts
import { GroupChannel, SendTextMessageParams, MentionedType } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

// Put mention info inside the message content
const params = new SendTextMessageParams({
  text: '@user1 Check this out!',
  mentionedInfo: {
    type: MentionedType.USERS,  // Mention specific users
    userIdList: ['user1'],
  },
});
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('@mention message sent:', data);
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/groupat.md`
- Document / heading: Send @mention messages / Handle @mention messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Incoming messages can be identified as mention messages via the `isMentioned` property:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('mention-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      if (msg.isMentioned) {
        console.log('Mentioned!', msg);
      }
    });
  },
}));
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/groupat.md`
- Document / heading: Send @mention messages / Handle @mention messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Incoming messages can be identified as mention messages via the `isMentioned` property:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('mention-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      if (msg.isMentioned) {
        console.log('Mentioned!', msg);
      }
    });
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/groupat.md`
- Document / heading: Send @mention messages / Handle @mention messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Incoming messages can be identified as mention messages via the `isMentioned` property:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('mention-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      if (msg.isMentioned) {
        console.log('Mentioned!', msg);
      }
    });
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/groupat.md`
- Document / heading: Send @mention messages / Handle @mention messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Incoming messages can be identified as mention messages via the `isMentioned` property:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('mention-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      if (msg.isMentioned) {
        console.log('Mentioned!', msg);
      }
    });
  },
}));
```

### `SendTextMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/groupat.md`
- Document / heading: Send @mention messages / Send an @mention message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Set `mentionedInfo` in the message content to mark this as a mention message:

Example excerpt:

```ts
import { GroupChannel, SendTextMessageParams, MentionedType } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

// Put mention info inside the message content
const params = new SendTextMessageParams({
  text: '@user1 Check this out!',
  mentionedInfo: {
    type: MentionedType.USERS,  // Mention specific users
    userIdList: ['user1'],
  },
});
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('@mention message sent:', data);
}
```

### `channel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/groupat.md`
- Document / heading: Send @mention messages / Send an @mention message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Set `mentionedInfo` in the message content to mark this as a mention message:

Example excerpt:

```ts
import { GroupChannel, SendTextMessageParams, MentionedType } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

// Put mention info inside the message content
const params = new SendTextMessageParams({
  text: '@user1 Check this out!',
  mentionedInfo: {
    type: MentionedType.USERS,  // Mention specific users
    userIdList: ['user1'],
  },
});
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('@mention message sent:', data);
}
```

### `messages.forEach`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/groupat.md`
- Document / heading: Send @mention messages / Handle @mention messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Incoming messages can be identified as mention messages via the `isMentioned` property:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

NCEngine.addMessageHandler('mention-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      if (msg.isMentioned) {
        console.log('Mentioned!', msg);
      }
    });
  },
}));
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `group-channel/join-group.md`
- Document / heading: Join a group / Join a group
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.join();
if (code === 0) {
  console.log('Joined group');
} else {
  console.log('Join failed. Code:', code);
}
```

### `channel.join`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `group-channel/join-group.md`
- Document / heading: Join a group / Join a group
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');
const { code } = await channel.join();
if (code === 0) {
  console.log('Joined group');
} else {
  console.log('Join failed. Code:', code);
}
```

## message

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/customize.md`
- Document / heading: Create custom message types / Send a custom message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After registering the type, send a custom message using `SendMessageParams` with the custom type identifier:

Example excerpt:

```ts
import { DirectChannel, SendMessageParams } from '@nexconn/chat';

interface CustomMessageContent {
  key1: string;
  key2: string;
}

const channel = new DirectChannel('<target-user-id>');

const params = new SendMessageParams<CustomMessageContent>(
  { key1: 'value1', key2: 'value2' },
  'App:Custom',
);
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Custom message sent:', data);
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/customize.md`
- Document / heading: Create custom message types / Receive custom messages
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Custom messages arrive through the standard message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

interface CustomMessageContent {
  key1: string;
  key2: string;
}

NCEngine.addMessageHandler('custom-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      if (msg.messageType === 'App:Custom') {
        const content = msg.content as CustomMessageContent;
        console.log('Custom message data:', content.key1, content.key2);
      }
    });
  },
}));
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/customize.md`
- Document / heading: Create custom message types / Receive custom messages
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Custom messages arrive through the standard message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

interface CustomMessageContent {
  key1: string;
  key2: string;
}

NCEngine.addMessageHandler('custom-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      if (msg.messageType === 'App:Custom') {
        const content = msg.content as CustomMessageContent;
        console.log('Custom message data:', content.key1, content.key2);
      }
    });
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/customize.md`
- Document / heading: Create custom message types / Register a custom message type
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Register your custom message types **before calling `connect`**. Use `NCEngine.registerCustomMessages` to define one or more types in a single call.

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

NCEngine.registerCustomMessages([
  {
    messageType: 'App:Custom',
    isPersited: true,
    isCounted: true,
  },
]);
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/customize.md`
- Document / heading: Create custom message types / Receive custom messages
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Custom messages arrive through the standard message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

interface CustomMessageContent {
  key1: string;
  key2: string;
}

NCEngine.addMessageHandler('custom-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      if (msg.messageType === 'App:Custom') {
        const content = msg.content as CustomMessageContent;
        console.log('Custom message data:', content.key1, content.key2);
      }
    });
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/customize.md`
- Document / heading: Create custom message types / Receive custom messages
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Custom messages arrive through the standard message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

interface CustomMessageContent {
  key1: string;
  key2: string;
}

NCEngine.addMessageHandler('custom-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      if (msg.messageType === 'App:Custom') {
        const content = msg.content as CustomMessageContent;
        console.log('Custom message data:', content.key1, content.key2);
      }
    });
  },
}));
```

### `NCEngine.registerCustomMessages`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/customize.md`
- Document / heading: Create custom message types / Register a custom message type
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Register your custom message types **before calling `connect`**. Use `NCEngine.registerCustomMessages` to define one or more types in a single call.

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

NCEngine.registerCustomMessages([
  {
    messageType: 'App:Custom',
    isPersited: true,
    isCounted: true,
  },
]);
```

### `SendMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/customize.md`
- Document / heading: Create custom message types / Send a custom message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After registering the type, send a custom message using `SendMessageParams` with the custom type identifier:

Example excerpt:

```ts
import { DirectChannel, SendMessageParams } from '@nexconn/chat';

interface CustomMessageContent {
  key1: string;
  key2: string;
}

const channel = new DirectChannel('<target-user-id>');

const params = new SendMessageParams<CustomMessageContent>(
  { key1: 'value1', key2: 'value2' },
  'App:Custom',
);
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Custom message sent:', data);
}
```

### `channel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/customize.md`
- Document / heading: Create custom message types / Send a custom message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: After registering the type, send a custom message using `SendMessageParams` with the custom type identifier:

Example excerpt:

```ts
import { DirectChannel, SendMessageParams } from '@nexconn/chat';

interface CustomMessageContent {
  key1: string;
  key2: string;
}

const channel = new DirectChannel('<target-user-id>');

const params = new SendMessageParams<CustomMessageContent>(
  { key1: 'value1', key2: 'value2' },
  'App:Custom',
);
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Custom message sent:', data);
}
```

### `messages.forEach`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/customize.md`
- Document / heading: Create custom message types / Receive custom messages
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Custom messages arrive through the standard message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler, Message } from '@nexconn/chat';

interface CustomMessageContent {
  key1: string;
  key2: string;
}

NCEngine.addMessageHandler('custom-handler', new MessageHandler({
  onMessageReceived({ messages }): void {
    messages.forEach((msg) => {
      if (msg.messageType === 'App:Custom') {
        const content = msg.content as CustomMessageContent;
        console.log('Custom message data:', content.key1, content.key2);
      }
    });
  },
}));
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view. Other participants still see the messages:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messages` | `Message<any>[]` | Yes | Message objects to delete for the current user |

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `isOk` | `boolean` | Whether the delete request succeeded |
| `code` | `number` | Status code. `0` means success. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First, retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  // Pass Message objects to deleteMessagesForMe
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete a message for all participants
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove a single message for everyone in the channel:

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleted for all participants');
  }
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view. Other participants still see the messages:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messages` | `Message<any>[]` | Yes | Message objects to delete for the current user |

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `isOk` | `boolean` | Whether the delete request succeeded |
| `code` | `number` | Status code. `0` means success. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First, retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  // Pass Message objects to deleteMessagesForMe
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete a message for all participants
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove a single message for everyone in the channel:

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleted for all participants');
  }
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view. Other participants still see the messages:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messages` | `Message<any>[]` | Yes | Message objects to delete for the current user |

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `isOk` | `boolean` | Whether the delete request succeeded |
| `code` | `number` | Status code. `0` means success. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First, retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  // Pass Message objects to deleteMessagesForMe
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete a message for all participants
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove a single message for everyone in the channel:

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleted for all participants');
  }
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete messages by timestamp
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Delete all messages in a channel before a given timestamp from your own view only:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `timestamp` | `number` | Yes | Clear messages sent before this Unix timestamp in milliseconds |

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.deleteMessagesForMeByTimestamp({ timestamp: Date.now() });
if (code === 0) {
  console.log('Messages cleared');
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view. Other participants still see the messages:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messages` | `Message<any>[]` | Yes | Message objects to delete for the current user |

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `isOk` | `boolean` | Whether the delete request succeeded |
| `code` | `number` | Status code. `0` means success. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First, retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  // Pass Message objects to deleteMessagesForMe
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete a message for all participants
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove a single message for everyone in the channel:

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleted for all participants');
  }
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete messages by timestamp
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Delete all messages in a channel before a given timestamp from your own view only:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `timestamp` | `number` | Yes | Clear messages sent before this Unix timestamp in milliseconds |

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.deleteMessagesForMeByTimestamp({ timestamp: Date.now() });
if (code === 0) {
  console.log('Messages cleared');
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view. Other participants still see the messages:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messages` | `Message<any>[]` | Yes | Message objects to delete for the current user |

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `isOk` | `boolean` | Whether the delete request succeeded |
| `code` | `number` | Status code. `0` means success. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First, retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  // Pass Message objects to deleteMessagesForMe
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `channel.deleteMessageForAll`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete a message for all participants
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove a single message for everyone in the channel:

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleted for all participants');
  }
}
```

### `channel.deleteMessagesForMe`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view. Other participants still see the messages:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messages` | `Message<any>[]` | Yes | Message objects to delete for the current user |

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `isOk` | `boolean` | Whether the delete request succeeded |
| `code` | `number` | Status code. `0` means success. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First, retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  // Pass Message objects to deleteMessagesForMe
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `channel.deleteMessagesForMeByTimestamp`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete messages by timestamp
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: Delete all messages in a channel before a given timestamp from your own view only:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `timestamp` | `number` | Yes | Clear messages sent before this Unix timestamp in milliseconds |

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.deleteMessagesForMeByTimestamp({ timestamp: Date.now() });
if (code === 0) {
  console.log('Messages cleared');
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete messages (for yourself only)
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove messages from your own view. Other participants still see the messages:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messages` | `Message<any>[]` | Yes | Message objects to delete for the current user |

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `isOk` | `boolean` | Whether the delete request succeeded |
| `code` | `number` | Status code. `0` means success. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First, retrieve the message objects you want to delete
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  // Pass Message objects to deleteMessagesForMe
  const { code: deleteCode } = await channel.deleteMessagesForMe([page.data[0]]);
  if (deleteCode === 0) {
    console.log('Message deleted for self');
  }
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/delete.md`
- Document / heading: Delete messages / Delete a message for all participants
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Remove a single message for everyone in the channel:

Example excerpt:

```ts
import { DirectChannel, BaseChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleted for all participants');
  }
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Set message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object (from a sent message or from history), then call `setMetadata`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve a message from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  await page.data[0].setMetadata({ reaction_like: 'user1' });
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Set message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object (from a sent message or from history), then call `setMetadata`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve a message from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  await page.data[0].setMetadata({ reaction_like: 'user1' });
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Set message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object (from a sent message or from history), then call `setMetadata`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve a message from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  await page.data[0].setMetadata({ reaction_like: 'user1' });
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Set message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object (from a sent message or from history), then call `setMetadata`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve a message from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  await page.data[0].setMetadata({ reaction_like: 'user1' });
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Set message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object (from a sent message or from history), then call `setMetadata`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve a message from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  await page.data[0].setMetadata({ reaction_like: 'user1' });
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Delete message metadata keys
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove specific keys from the metadata:

Example excerpt:

```ts
import { Message } from '@nexconn/chat';

// sentMessage is a Message<T> returned from sendMessage or fetched from history
const { code } = await sentMessage.deleteMetadata(['reaction_like']);
if (code === 0) {
  console.log('Metadata key removed');
}
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive metadata update and delete events:

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageMetadataUpdatedEvent, MessageMetadataDeletedEvent } from '@nexconn/chat';

NCEngine.addMessageHandler('meta-handler', new MessageHandler({
  onMessageMetadataUpdated(event: MessageMetadataUpdatedEvent): void {
    console.log('Metadata updated:', event.metadata);
  },
  onMessageMetadataDeleted(event: MessageMetadataDeletedEvent): void {
    console.log('Metadata keys deleted:', event.keys);
  },
}));

// Remove the handler when no longer needed
NCEngine.removeMessageHandler('meta-handler');
```

### `MessageMetadataDeletedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive metadata update and delete events:

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageMetadataUpdatedEvent, MessageMetadataDeletedEvent } from '@nexconn/chat';

NCEngine.addMessageHandler('meta-handler', new MessageHandler({
  onMessageMetadataUpdated(event: MessageMetadataUpdatedEvent): void {
    console.log('Metadata updated:', event.metadata);
  },
  onMessageMetadataDeleted(event: MessageMetadataDeletedEvent): void {
    console.log('Metadata keys deleted:', event.keys);
  },
}));

// Remove the handler when no longer needed
NCEngine.removeMessageHandler('meta-handler');
```

### `MessageMetadataUpdatedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive metadata update and delete events:

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageMetadataUpdatedEvent, MessageMetadataDeletedEvent } from '@nexconn/chat';

NCEngine.addMessageHandler('meta-handler', new MessageHandler({
  onMessageMetadataUpdated(event: MessageMetadataUpdatedEvent): void {
    console.log('Metadata updated:', event.metadata);
  },
  onMessageMetadataDeleted(event: MessageMetadataDeletedEvent): void {
    console.log('Metadata keys deleted:', event.keys);
  },
}));

// Remove the handler when no longer needed
NCEngine.removeMessageHandler('meta-handler');
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive metadata update and delete events:

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageMetadataUpdatedEvent, MessageMetadataDeletedEvent } from '@nexconn/chat';

NCEngine.addMessageHandler('meta-handler', new MessageHandler({
  onMessageMetadataUpdated(event: MessageMetadataUpdatedEvent): void {
    console.log('Metadata updated:', event.metadata);
  },
  onMessageMetadataDeleted(event: MessageMetadataDeletedEvent): void {
    console.log('Metadata keys deleted:', event.keys);
  },
}));

// Remove the handler when no longer needed
NCEngine.removeMessageHandler('meta-handler');
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive metadata update and delete events:

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageMetadataUpdatedEvent, MessageMetadataDeletedEvent } from '@nexconn/chat';

NCEngine.addMessageHandler('meta-handler', new MessageHandler({
  onMessageMetadataUpdated(event: MessageMetadataUpdatedEvent): void {
    console.log('Metadata updated:', event.metadata);
  },
  onMessageMetadataDeleted(event: MessageMetadataDeletedEvent): void {
    console.log('Metadata keys deleted:', event.keys);
  },
}));

// Remove the handler when no longer needed
NCEngine.removeMessageHandler('meta-handler');
```

### `NCEngine.removeMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive metadata update and delete events:

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageMetadataUpdatedEvent, MessageMetadataDeletedEvent } from '@nexconn/chat';

NCEngine.addMessageHandler('meta-handler', new MessageHandler({
  onMessageMetadataUpdated(event: MessageMetadataUpdatedEvent): void {
    console.log('Metadata updated:', event.metadata);
  },
  onMessageMetadataDeleted(event: MessageMetadataDeletedEvent): void {
    console.log('Metadata keys deleted:', event.keys);
  },
}));

// Remove the handler when no longer needed
NCEngine.removeMessageHandler('meta-handler');
```

### `SendTextMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Set message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object (from a sent message or from history), then call `setMetadata`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve a message from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  await page.data[0].setMetadata({ reaction_like: 'user1' });
}
```

### `channel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Set message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object (from a sent message or from history), then call `setMetadata`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve a message from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  await page.data[0].setMetadata({ reaction_like: 'user1' });
}
```

### `message.deleteMetadata`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / How it works
- Browser UAT: `unknown`
- Confidence: `low`

### `message.setMetadata`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / How it works
- Browser UAT: `unknown`
- Confidence: `low`

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Set message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object (from a sent message or from history), then call `setMetadata`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve a message from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  await page.data[0].setMetadata({ reaction_like: 'user1' });
}
```

### `sentMessage.deleteMetadata`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Delete message metadata keys
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove specific keys from the metadata:

Example excerpt:

```ts
import { Message } from '@nexconn/chat';

// sentMessage is a Message<T> returned from sendMessage or fetched from history
const { code } = await sentMessage.deleteMetadata(['reaction_like']);
if (code === 0) {
  console.log('Metadata key removed');
}
```

### `sentMessage.setMetadata`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/expansion.md`
- Document / heading: Manage message metadata / Set message metadata
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: First retrieve a `Message` object (from a sent message or from history), then call `setMetadata`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Option 1: Use the message object returned from sendMessage
const { code, data: sentMessage } = await channel.sendMessage(
  new SendTextMessageParams({ text: 'Hello!' }),
);

if (code === 0 && sentMessage) {
  const { code: metaCode } = await sentMessage.setMetadata({
    reaction_like: 'user1,user2',
    translated: 'true',
  });
  if (metaCode === 0) {
    console.log('Metadata updated');
  }
}

// Option 2: Retrieve a message from history
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 1,
  isAscending: false,
});
const { code: histCode, data: page } = await query.loadNextPage();
if (histCode === 0 && page.data.length > 0) {
  await page.data[0].setMetadata({ reaction_like: 'user1' });
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/get-history.md`
- Document / heading: Get message history / Get remote messages for a channel
- Browser UAT: `auto`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelIdentifier` | `ChannelIdentifier` | Yes | The channel identifier (use `channel.identifier`) |
| `startTime` | `number` | No | Unix timestamp in milliseconds. Defines the starting point for paginated history. |
| `pageSize` | `number` | No | Number of messages to fetch. Valid range: 1–100. Default: `20`. |
| `isAscending` | `boolean` | No | `false` for descending (newest first), `true` for ascending (oldest first). Default: `false`. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Start time — fetches messages before this timestamp
  pageSize: 20,          // Number of messages per page (valid range: 1–100)
  isAscending: false,    // false: descending (newest first), true: ascending
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  const messages: Message<Record<string, any>>[] = page.data;
  console.log('Messages:', messages);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/get-history.md`
- Document / heading: Get message history / Get remote messages for a channel
- Browser UAT: `auto`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelIdentifier` | `ChannelIdentifier` | Yes | The channel identifier (use `channel.identifier`) |
| `startTime` | `number` | No | Unix timestamp in milliseconds. Defines the starting point for paginated history. |
| `pageSize` | `number` | No | Number of messages to fetch. Valid range: 1–100. Default: `20`. |
| `isAscending` | `boolean` | No | `false` for descending (newest first), `true` for ascending (oldest first). Default: `false`. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Start time — fetches messages before this timestamp
  pageSize: 20,          // Number of messages per page (valid range: 1–100)
  isAscending: false,    // false: descending (newest first), true: ascending
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  const messages: Message<Record<string, any>>[] = page.data;
  console.log('Messages:', messages);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/get-history.md`
- Document / heading: Get message history / Get remote messages for a channel
- Browser UAT: `auto`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelIdentifier` | `ChannelIdentifier` | Yes | The channel identifier (use `channel.identifier`) |
| `startTime` | `number` | No | Unix timestamp in milliseconds. Defines the starting point for paginated history. |
| `pageSize` | `number` | No | Number of messages to fetch. Valid range: 1–100. Default: `20`. |
| `isAscending` | `boolean` | No | `false` for descending (newest first), `true` for ascending (oldest first). Default: `false`. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Start time — fetches messages before this timestamp
  pageSize: 20,          // Number of messages per page (valid range: 1–100)
  isAscending: false,    // false: descending (newest first), true: ascending
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  const messages: Message<Record<string, any>>[] = page.data;
  console.log('Messages:', messages);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/get-history.md`
- Document / heading: Get message history / Get remote messages for a channel
- Browser UAT: `auto`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelIdentifier` | `ChannelIdentifier` | Yes | The channel identifier (use `channel.identifier`) |
| `startTime` | `number` | No | Unix timestamp in milliseconds. Defines the starting point for paginated history. |
| `pageSize` | `number` | No | Number of messages to fetch. Valid range: 1–100. Default: `20`. |
| `isAscending` | `boolean` | No | `false` for descending (newest first), `true` for ascending (oldest first). Default: `false`. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Start time — fetches messages before this timestamp
  pageSize: 20,          // Number of messages per page (valid range: 1–100)
  isAscending: false,    // false: descending (newest first), true: ascending
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  const messages: Message<Record<string, any>>[] = page.data;
  console.log('Messages:', messages);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/get-history.md`
- Document / heading: Get message history / Get remote messages for a channel
- Browser UAT: `auto`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelIdentifier` | `ChannelIdentifier` | Yes | The channel identifier (use `channel.identifier`) |
| `startTime` | `number` | No | Unix timestamp in milliseconds. Defines the starting point for paginated history. |
| `pageSize` | `number` | No | Number of messages to fetch. Valid range: 1–100. Default: `20`. |
| `isAscending` | `boolean` | No | `false` for descending (newest first), `true` for ascending (oldest first). Default: `false`. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Start time — fetches messages before this timestamp
  pageSize: 20,          // Number of messages per page (valid range: 1–100)
  isAscending: false,    // false: descending (newest first), true: ascending
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  const messages: Message<Record<string, any>>[] = page.data;
  console.log('Messages:', messages);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/get-history.md`
- Document / heading: Get message history / Get remote messages for a channel
- Browser UAT: `auto`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelIdentifier` | `ChannelIdentifier` | Yes | The channel identifier (use `channel.identifier`) |
| `startTime` | `number` | No | Unix timestamp in milliseconds. Defines the starting point for paginated history. |
| `pageSize` | `number` | No | Number of messages to fetch. Valid range: 1–100. Default: `20`. |
| `isAscending` | `boolean` | No | `false` for descending (newest first), `true` for ascending (oldest first). Default: `false`. |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(), // Start time — fetches messages before this timestamp
  pageSize: 20,          // Number of messages per page (valid range: 1–100)
  isAscending: false,    // false: descending (newest first), true: ascending
});
const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  const messages: Message<Record<string, any>>[] = page.data;
  console.log('Messages:', messages);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/get-history.md`
- Document / heading: Get message history / Paginated loading
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: To load earlier messages, call `loadNextPage()` again on the same query object. The query automatically tracks the last fetched position:

Example excerpt:

```ts
const nextPage = await query.loadNextPage();
if (nextPage.code === 0) {
  console.log('Next page:', nextPage.data.data);
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method, passing the `Message` object and the new content:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First retrieve the message object you want to modify
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated message content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method, passing the `Message` object and the new content:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First retrieve the message object you want to modify
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated message content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `BaseChannel.updateMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method, passing the `Message` object and the new content:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First retrieve the message object you want to modify
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated message content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method, passing the `Message` object and the new content:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First retrieve the message object you want to modify
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated message content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method, passing the `Message` object and the new content:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First retrieve the message object you want to modify
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated message content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method, passing the `Message` object and the new content:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First retrieve the message object you want to modify
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated message content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/modify-message.md`
- Document / heading: Update a message / Handle message update notifications
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When a message is updated, all connected users receive the updated message through the message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('message-handler', new MessageHandler({
  onMessagesUpdated({ messages }) {
    messages.forEach((message) => {
      console.log('Message updated:', message.messageId, message.content);
    });
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/modify-message.md`
- Document / heading: Update a message / Handle message update notifications
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When a message is updated, all connected users receive the updated message through the message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('message-handler', new MessageHandler({
  onMessagesUpdated({ messages }) {
    messages.forEach((message) => {
      console.log('Message updated:', message.messageId, message.content);
    });
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/modify-message.md`
- Document / heading: Update a message / Handle message update notifications
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When a message is updated, all connected users receive the updated message through the message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('message-handler', new MessageHandler({
  onMessagesUpdated({ messages }) {
    messages.forEach((message) => {
      console.log('Message updated:', message.messageId, message.content);
    });
  },
}));
```

### `TextMessageContent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method, passing the `Message` object and the new content:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First retrieve the message object you want to modify
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated message content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `messages.forEach`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/modify-message.md`
- Document / heading: Update a message / Handle message update notifications
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When a message is updated, all connected users receive the updated message through the message listener:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('message-handler', new MessageHandler({
  onMessagesUpdated({ messages }) {
    messages.forEach((message) => {
      console.log('Message updated:', message.messageId, message.content);
    });
  },
}));
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/modify-message.md`
- Document / heading: Update a message / Update a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Use the static `BaseChannel.updateMessage` method, passing the `Message` object and the new content:

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageId` | `string` | Yes | The server-assigned message ID of the message to update |
| `channelIdentifier` | `ChannelIdentifier` | Yes | The identifier of the channel the message belongs to |
| `content` | `T` | Yes | The new message content as a plain object |

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message, TextMessageContent } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// First retrieve the message object you want to modify
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const message = page.data[0] as Message<TextMessageContent>;
  const { code: updateCode } = await BaseChannel.updateMessage<TextMessageContent>({
    messageId: message.messageId,
    channelIdentifier: channel.identifier,
    content: { text: 'Updated message content' }, // Plain content object
  });
  if (updateCode === 0) {
    console.log('Message updated');
  } else {
    console.log('Update failed. Code:', updateCode);
  }
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/read-receipt.md`
- Document / heading: Use read receipts / Query read receipt users (group channels)
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: In group channels, use `BaseChannel.createMessagesReadReceiptUsersQuery()` to query which members have read a specific message:

Example excerpt:

```ts
import { BaseChannel, MessageReadReceiptStatus, GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

const query = BaseChannel.createMessagesReadReceiptUsersQuery({
  channelIdentifier: channel.identifier,
  messageId: '<message-uid>',
  pageSize: 20,
  status: MessageReadReceiptStatus.READ,
});
const { code, data } = await query.loadNextPage();
if (code === 0) {
  console.log('Users who read the message:', data);
}
```

### `BaseChannel.createMessagesReadReceiptUsersQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/read-receipt.md`
- Document / heading: Use read receipts / Query read receipt users (group channels)
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: In group channels, use `BaseChannel.createMessagesReadReceiptUsersQuery()` to query which members have read a specific message:

Example excerpt:

```ts
import { BaseChannel, MessageReadReceiptStatus, GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

const query = BaseChannel.createMessagesReadReceiptUsersQuery({
  channelIdentifier: channel.identifier,
  messageId: '<message-uid>',
  pageSize: 20,
  status: MessageReadReceiptStatus.READ,
});
const { code, data } = await query.loadNextPage();
if (code === 0) {
  console.log('Users who read the message:', data);
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/read-receipt.md`
- Document / heading: Use read receipts / Send a read receipt
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: After the user reads messages, send a read receipt by calling `sendReadReceiptResponse` on the channel, passing the message IDs:

Parameters/options:

| Parameter | Type | Description |
|:---|:---|:---|
| `messageIds` | `string[]` | Array of message unique IDs that were read |

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.sendReadReceiptResponse(['<message-uid-1>', '<message-uid-2>']);
if (code === 0) {
  console.log('Read receipt sent');
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/read-receipt.md`
- Document / heading: Use read receipts / Query read receipt users (group channels)
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: In group channels, use `BaseChannel.createMessagesReadReceiptUsersQuery()` to query which members have read a specific message:

Example excerpt:

```ts
import { BaseChannel, MessageReadReceiptStatus, GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

const query = BaseChannel.createMessagesReadReceiptUsersQuery({
  channelIdentifier: channel.identifier,
  messageId: '<message-uid>',
  pageSize: 20,
  status: MessageReadReceiptStatus.READ,
});
const { code, data } = await query.loadNextPage();
if (code === 0) {
  console.log('Users who read the message:', data);
}
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/read-receipt.md`
- Document / heading: Use read receipts / Listen for read receipt responses
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive read receipt notifications:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('receipt-handler', new MessageHandler({
  onMessageReceiptResponse({ responses }) {
    console.log('Read receipts received:', responses);
  },
}));
```

### `MessageHandler.onMessageReceiptResponse`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/read-receipt.md`
- Document / heading: Use read receipts / How it works
- Browser UAT: `manual`
- Confidence: `low`
- Summary: 1. The sender sends a message. 2. The recipient reads the message and sends a read receipt. 3. The sender receives the read receipt notification via `MessageHandler.onMessageReceiptResponse`.

### `MessageReadReceiptStatus`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/read-receipt.md`
- Document / heading: Use read receipts / Query read receipt users (group channels)
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: In group channels, use `BaseChannel.createMessagesReadReceiptUsersQuery()` to query which members have read a specific message:

Example excerpt:

```ts
import { BaseChannel, MessageReadReceiptStatus, GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

const query = BaseChannel.createMessagesReadReceiptUsersQuery({
  channelIdentifier: channel.identifier,
  messageId: '<message-uid>',
  pageSize: 20,
  status: MessageReadReceiptStatus.READ,
});
const { code, data } = await query.loadNextPage();
if (code === 0) {
  console.log('Users who read the message:', data);
}
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/read-receipt.md`
- Document / heading: Use read receipts / Listen for read receipt responses
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive read receipt notifications:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('receipt-handler', new MessageHandler({
  onMessageReceiptResponse({ responses }) {
    console.log('Read receipts received:', responses);
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/read-receipt.md`
- Document / heading: Use read receipts / Listen for read receipt responses
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive read receipt notifications:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('receipt-handler', new MessageHandler({
  onMessageReceiptResponse({ responses }) {
    console.log('Read receipts received:', responses);
  },
}));
```

### `channel.sendReadReceiptResponse`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/read-receipt.md`
- Document / heading: Use read receipts / Send a read receipt
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: After the user reads messages, send a read receipt by calling `sendReadReceiptResponse` on the channel, passing the message IDs:

Parameters/options:

| Parameter | Type | Description |
|:---|:---|:---|
| `messageIds` | `string[]` | Array of message unique IDs that were read |

Example excerpt:

```ts
import { DirectChannel } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');
const { code } = await channel.sendReadReceiptResponse(['<message-uid-1>', '<message-uid-2>']);
if (code === 0) {
  console.log('Read receipt sent');
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/read-receipt.md`
- Document / heading: Use read receipts / Query read receipt users (group channels)
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: In group channels, use `BaseChannel.createMessagesReadReceiptUsersQuery()` to query which members have read a specific message:

Example excerpt:

```ts
import { BaseChannel, MessageReadReceiptStatus, GroupChannel } from '@nexconn/chat';

const channel = new GroupChannel('<group-id>');

const query = BaseChannel.createMessagesReadReceiptUsersQuery({
  channelIdentifier: channel.identifier,
  messageId: '<message-uid>',
  pageSize: 20,
  status: MessageReadReceiptStatus.READ,
});
const { code, data } = await query.loadNextPage();
if (code === 0) {
  console.log('Users who read the message:', data);
}
```

### `BaseChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/recall.md`
- Document / heading: Delete a message / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: First retrieve the message object, then call `deleteMessageForAll`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleteed for all participants');
  } else {
    console.log('Delete failed. Code:', recallCode);
  }
}
```

### `BaseChannel.createMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/recall.md`
- Document / heading: Delete a message / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: First retrieve the message object, then call `deleteMessageForAll`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleteed for all participants');
  } else {
    console.log('Delete failed. Code:', recallCode);
  }
}
```

### `Date.now`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/recall.md`
- Document / heading: Delete a message / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: First retrieve the message object, then call `deleteMessageForAll`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleteed for all participants');
  } else {
    console.log('Delete failed. Code:', recallCode);
  }
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/recall.md`
- Document / heading: Delete a message / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: First retrieve the message object, then call `deleteMessageForAll`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleteed for all participants');
  } else {
    console.log('Delete failed. Code:', recallCode);
  }
}
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/recall.md`
- Document / heading: Delete a message / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: First retrieve the message object, then call `deleteMessageForAll`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleteed for all participants');
  } else {
    console.log('Delete failed. Code:', recallCode);
  }
}
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/recall.md`
- Document / heading: Delete a message / Handle deletion notifications
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When a message is deleted, all connected users receive a notification through the message listener. Update your UI to reflect the change:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('recall-handler', new MessageHandler({
  onMessageDeleted({ messages }): void {
    messages.forEach((msg) => {
      console.log('Message recalled:', msg.messageId);
    });
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/recall.md`
- Document / heading: Delete a message / Handle deletion notifications
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When a message is deleted, all connected users receive a notification through the message listener. Update your UI to reflect the change:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('recall-handler', new MessageHandler({
  onMessageDeleted({ messages }): void {
    messages.forEach((msg) => {
      console.log('Message recalled:', msg.messageId);
    });
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/recall.md`
- Document / heading: Delete a message / Handle deletion notifications
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When a message is deleted, all connected users receive a notification through the message listener. Update your UI to reflect the change:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('recall-handler', new MessageHandler({
  onMessageDeleted({ messages }): void {
    messages.forEach((msg) => {
      console.log('Message recalled:', msg.messageId);
    });
  },
}));
```

### `channel.deleteMessageForAll`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/recall.md`
- Document / heading: Delete a message / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: First retrieve the message object, then call `deleteMessageForAll`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleteed for all participants');
  } else {
    console.log('Delete failed. Code:', recallCode);
  }
}
```

### `messages.forEach`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/recall.md`
- Document / heading: Delete a message / Handle deletion notifications
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: When a message is deleted, all connected users receive a notification through the message listener. Update your UI to reflect the change:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('recall-handler', new MessageHandler({
  onMessageDeleted({ messages }): void {
    messages.forEach((msg) => {
      console.log('Message recalled:', msg.messageId);
    });
  },
}));
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/recall.md`
- Document / heading: Delete a message / Delete a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: First retrieve the message object, then call `deleteMessageForAll`:

Example excerpt:

```ts
import { DirectChannel, BaseChannel, Message } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Retrieve the message object you want to recall
const query = BaseChannel.createMessagesQuery({
  channelIdentifier: channel.identifier,
  startTime: Date.now(),
  pageSize: 20,
  isAscending: false,
});
const { code, data: page } = await query.loadNextPage();

if (code === 0 && page.data.length > 0) {
  const { code: deleteCode } = await channel.deleteMessageForAll(page.data[0]);
  if (deleteCode === 0) {
    console.log('Message deleteed for all participants');
  } else {
    console.log('Delete failed. Code:', recallCode);
  }
}
```

### `ChannelType`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/receive.md`
- Document / heading: Receive messages / Message object properties
- Browser UAT: `unknown`
- Confidence: `low`
- Summary: Each received message contains the following properties:

### `ImageMessageContent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/receive.md`
- Document / heading: Receive messages / Handle different message types
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageType, TextMessageContent, ImageMessageContent } from '@nexconn/chat';

NCEngine.addMessageHandler('type-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    messages.forEach((msg) => {
      switch (msg.messageType) {
        case MessageType.TEXT: {
          const content = msg.content as TextMessageContent;
          console.log('Text:', content.text);
          break;
        }
        case MessageType.IMAGE: {
          const content = msg.content as ImageMessageContent;
          console.log('Image URL:', content.remoteUrl);
          break;
        }
        default:
          console.log('Other message type:', msg.messageType);
      }
    });
  },
}));
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/receive.md`
- Document / heading: Receive messages / Register a message listener
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use `NCEngine.addMessageHandler` to register a handler that receives all incoming messages. Register the listener before calling `connect`.

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('my-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    messages.forEach((msg) => {
      console.log('Received:', msg.messageType, msg.content);
    });
  },
}));
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/receive.md`
- Document / heading: Receive messages / Handle different message types
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageType, TextMessageContent, ImageMessageContent } from '@nexconn/chat';

NCEngine.addMessageHandler('type-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    messages.forEach((msg) => {
      switch (msg.messageType) {
        case MessageType.TEXT: {
          const content = msg.content as TextMessageContent;
          console.log('Text:', content.text);
          break;
        }
        case MessageType.IMAGE: {
          const content = msg.content as ImageMessageContent;
          console.log('Image URL:', content.remoteUrl);
          break;
        }
        default:
          console.log('Other message type:', msg.messageType);
      }
    });
  },
}));
```

### `MessageType`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/receive.md`
- Document / heading: Receive messages / Handle different message types
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageType, TextMessageContent, ImageMessageContent } from '@nexconn/chat';

NCEngine.addMessageHandler('type-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    messages.forEach((msg) => {
      switch (msg.messageType) {
        case MessageType.TEXT: {
          const content = msg.content as TextMessageContent;
          console.log('Text:', content.text);
          break;
        }
        case MessageType.IMAGE: {
          const content = msg.content as ImageMessageContent;
          console.log('Image URL:', content.remoteUrl);
          break;
        }
        default:
          console.log('Other message type:', msg.messageType);
      }
    });
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/receive.md`
- Document / heading: Receive messages / Register a message listener
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use `NCEngine.addMessageHandler` to register a handler that receives all incoming messages. Register the listener before calling `connect`.

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('my-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    messages.forEach((msg) => {
      console.log('Received:', msg.messageType, msg.content);
    });
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/receive.md`
- Document / heading: Receive messages / Handle different message types
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageType, TextMessageContent, ImageMessageContent } from '@nexconn/chat';

NCEngine.addMessageHandler('type-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    messages.forEach((msg) => {
      switch (msg.messageType) {
        case MessageType.TEXT: {
          const content = msg.content as TextMessageContent;
          console.log('Text:', content.text);
          break;
        }
        case MessageType.IMAGE: {
          const content = msg.content as ImageMessageContent;
          console.log('Image URL:', content.remoteUrl);
          break;
        }
        default:
          console.log('Other message type:', msg.messageType);
      }
    });
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/receive.md`
- Document / heading: Receive messages / Register a message listener
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use `NCEngine.addMessageHandler` to register a handler that receives all incoming messages. Register the listener before calling `connect`.

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('my-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    messages.forEach((msg) => {
      console.log('Received:', msg.messageType, msg.content);
    });
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/receive.md`
- Document / heading: Receive messages / Handle different message types
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageType, TextMessageContent, ImageMessageContent } from '@nexconn/chat';

NCEngine.addMessageHandler('type-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    messages.forEach((msg) => {
      switch (msg.messageType) {
        case MessageType.TEXT: {
          const content = msg.content as TextMessageContent;
          console.log('Text:', content.text);
          break;
        }
        case MessageType.IMAGE: {
          const content = msg.content as ImageMessageContent;
          console.log('Image URL:', content.remoteUrl);
          break;
        }
        default:
          console.log('Other message type:', msg.messageType);
      }
    });
  },
}));
```

### `NCEngine.removeMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/receive.md`
- Document / heading: Receive messages / Remove a message listener
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
NCEngine.removeMessageHandler('my-handler');
```

### `T`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/receive.md`
- Document / heading: Receive messages / Message object properties
- Browser UAT: `unknown`
- Confidence: `low`
- Summary: Each received message contains the following properties:

### `TextMessageContent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/receive.md`
- Document / heading: Receive messages / Handle different message types
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageType, TextMessageContent, ImageMessageContent } from '@nexconn/chat';

NCEngine.addMessageHandler('type-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    messages.forEach((msg) => {
      switch (msg.messageType) {
        case MessageType.TEXT: {
          const content = msg.content as TextMessageContent;
          console.log('Text:', content.text);
          break;
        }
        case MessageType.IMAGE: {
          const content = msg.content as ImageMessageContent;
          console.log('Image URL:', content.remoteUrl);
          break;
        }
        default:
          console.log('Other message type:', msg.messageType);
      }
    });
  },
}));
```

### `messages.forEach`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/receive.md`
- Document / heading: Receive messages / Register a message listener
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use `NCEngine.addMessageHandler` to register a handler that receives all incoming messages. Register the listener before calling `connect`.

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('my-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    messages.forEach((msg) => {
      console.log('Received:', msg.messageType, msg.content);
    });
  },
}));
```

### `messages.forEach`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/receive.md`
- Document / heading: Receive messages / Handle different message types
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageType, TextMessageContent, ImageMessageContent } from '@nexconn/chat';

NCEngine.addMessageHandler('type-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    messages.forEach((msg) => {
      switch (msg.messageType) {
        case MessageType.TEXT: {
          const content = msg.content as TextMessageContent;
          console.log('Text:', content.text);
          break;
        }
        case MessageType.IMAGE: {
          const content = msg.content as ImageMessageContent;
          console.log('Image URL:', content.remoteUrl);
          break;
        }
        default:
          console.log('Other message type:', msg.messageType);
      }
    });
  },
}));
```

### `CommunitySubChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/send.md`
- Document / heading: Send a message / Send to different channel types
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import {
  GroupChannel,
  OpenChannel,
  CommunitySubChannel,
  SendTextMessageParams,
} from '@nexconn/chat';

// Send to a group channel
const groupChannel = new GroupChannel('<group-id>');
await groupChannel.sendMessage(new SendTextMessageParams({ text: 'Hi group!' }));

// Send to an open channel
const openChannel = new OpenChannel('<open-channel-id>');
await openChannel.sendMessage(new SendTextMessageParams({ text: 'Hi open channel!' }));

// Send to a community subchannel
const subChannel = new CommunitySubChannel('<community-id>', '<subchannel-id>');
await subChannel.sendMessage(new SendTextMessageParams({ text: 'Hi community!' }));
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/send.md`
- Document / heading: Send a message / Send a text message
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { DirectChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

const params = new SendTextMessageParams({ text: 'Hello!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `DirectChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/send.md`
- Document / heading: Send a message / Send a media message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Media messages (images, files, voice) are uploaded to the file server first, then sent as a message containing the remote URL. Use the `Helper` factory methods to create the parameter object for each media type.

Example excerpt:

```ts
import { DirectChannel, Helper } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Use the factory method to build SendImageMessageParams
const result = await Helper.createSendImageMessageParams(file); // file: File object from <input type="file">
if (!result.isOk) {
  console.log('Failed to prepare image params. Code:', result.code);
  return;
}

const params = result.data;
params.onUploadProgress = (progress, msg) => {
  console.log('Upload progress:', progress); // 0–100
};
params.onUploadComplete = (remoteUrl, msg) => {
  console.log('Upload complete:', remoteUrl);
};
params.onUploadError = (code, msg) => {
  console.log('Upload failed. Code:', code);
};

const { code, data } = await channel.sendMediaMessage(params);
if (code === 0) {
  console.log('Media message sent:', data);
}
```

### `GroupChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/send.md`
- Document / heading: Send a message / Send to different channel types
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import {
  GroupChannel,
  OpenChannel,
  CommunitySubChannel,
  SendTextMessageParams,
} from '@nexconn/chat';

// Send to a group channel
const groupChannel = new GroupChannel('<group-id>');
await groupChannel.sendMessage(new SendTextMessageParams({ text: 'Hi group!' }));

// Send to an open channel
const openChannel = new OpenChannel('<open-channel-id>');
await openChannel.sendMessage(new SendTextMessageParams({ text: 'Hi open channel!' }));

// Send to a community subchannel
const subChannel = new CommunitySubChannel('<community-id>', '<subchannel-id>');
await subChannel.sendMessage(new SendTextMessageParams({ text: 'Hi community!' }));
```

### `Helper`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/send.md`
- Document / heading: Send a message / Send a media message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Media messages (images, files, voice) are uploaded to the file server first, then sent as a message containing the remote URL. Use the `Helper` factory methods to create the parameter object for each media type.

Example excerpt:

```ts
import { DirectChannel, Helper } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Use the factory method to build SendImageMessageParams
const result = await Helper.createSendImageMessageParams(file); // file: File object from <input type="file">
if (!result.isOk) {
  console.log('Failed to prepare image params. Code:', result.code);
  return;
}

const params = result.data;
params.onUploadProgress = (progress, msg) => {
  console.log('Upload progress:', progress); // 0–100
};
params.onUploadComplete = (remoteUrl, msg) => {
  console.log('Upload complete:', remoteUrl);
};
params.onUploadError = (code, msg) => {
  console.log('Upload failed. Code:', code);
};

const { code, data } = await channel.sendMediaMessage(params);
if (code === 0) {
  console.log('Media message sent:', data);
}
```

### `Helper.createSendImageMessageParams`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Send a media message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Media messages (images, files, voice) are uploaded to the file server first, then sent as a message containing the remote URL. Use the `Helper` factory methods to create the parameter object for each media type.

Example excerpt:

```ts
import { DirectChannel, Helper } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Use the factory method to build SendImageMessageParams
const result = await Helper.createSendImageMessageParams(file); // file: File object from <input type="file">
if (!result.isOk) {
  console.log('Failed to prepare image params. Code:', result.code);
  return;
}

const params = result.data;
params.onUploadProgress = (progress, msg) => {
  console.log('Upload progress:', progress); // 0–100
};
params.onUploadComplete = (remoteUrl, msg) => {
  console.log('Upload complete:', remoteUrl);
};
params.onUploadError = (code, msg) => {
  console.log('Upload failed. Code:', code);
};

const { code, data } = await channel.sendMediaMessage(params);
if (code === 0) {
  console.log('Media message sent:', data);
}
```

### `MessageType`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/send.md`
- Document / heading: Send a message / Message types
- Browser UAT: `auto`
- Confidence: `low`
- Summary: The SDK provides several built-in message types via the `MessageType` enum:

### `MessageType.COMBINE`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Message types
- Browser UAT: `auto`
- Confidence: `low`
- Summary: The SDK provides several built-in message types via the `MessageType` enum:

### `MessageType.FILE`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Message types
- Browser UAT: `auto`
- Confidence: `low`
- Summary: The SDK provides several built-in message types via the `MessageType` enum:

### `MessageType.GIF`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Message types
- Browser UAT: `auto`
- Confidence: `low`
- Summary: The SDK provides several built-in message types via the `MessageType` enum:

### `MessageType.HD_VOICE`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Message types
- Browser UAT: `auto`
- Confidence: `low`
- Summary: The SDK provides several built-in message types via the `MessageType` enum:

### `MessageType.IMAGE`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Message types
- Browser UAT: `auto`
- Confidence: `low`
- Summary: The SDK provides several built-in message types via the `MessageType` enum:

### `MessageType.LOCATION`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Message types
- Browser UAT: `auto`
- Confidence: `low`
- Summary: The SDK provides several built-in message types via the `MessageType` enum:

### `MessageType.REFERENCE`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Message types
- Browser UAT: `auto`
- Confidence: `low`
- Summary: The SDK provides several built-in message types via the `MessageType` enum:

### `MessageType.TEXT`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Message types
- Browser UAT: `auto`
- Confidence: `low`
- Summary: The SDK provides several built-in message types via the `MessageType` enum:

### `NCEngine.connect`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Prerequisites
- Browser UAT: `requires-auth`
- Confidence: `low`

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/send.md`
- Document / heading: Send a message / Send to different channel types
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import {
  GroupChannel,
  OpenChannel,
  CommunitySubChannel,
  SendTextMessageParams,
} from '@nexconn/chat';

// Send to a group channel
const groupChannel = new GroupChannel('<group-id>');
await groupChannel.sendMessage(new SendTextMessageParams({ text: 'Hi group!' }));

// Send to an open channel
const openChannel = new OpenChannel('<open-channel-id>');
await openChannel.sendMessage(new SendTextMessageParams({ text: 'Hi open channel!' }));

// Send to a community subchannel
const subChannel = new CommunitySubChannel('<community-id>', '<subchannel-id>');
await subChannel.sendMessage(new SendTextMessageParams({ text: 'Hi community!' }));
```

### `SendTextMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/send.md`
- Document / heading: Send a message / Send a text message
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { DirectChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

const params = new SendTextMessageParams({ text: 'Hello!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `SendTextMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/send.md`
- Document / heading: Send a message / Send to different channel types
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import {
  GroupChannel,
  OpenChannel,
  CommunitySubChannel,
  SendTextMessageParams,
} from '@nexconn/chat';

// Send to a group channel
const groupChannel = new GroupChannel('<group-id>');
await groupChannel.sendMessage(new SendTextMessageParams({ text: 'Hi group!' }));

// Send to an open channel
const openChannel = new OpenChannel('<open-channel-id>');
await openChannel.sendMessage(new SendTextMessageParams({ text: 'Hi open channel!' }));

// Send to a community subchannel
const subChannel = new CommunitySubChannel('<community-id>', '<subchannel-id>');
await subChannel.sendMessage(new SendTextMessageParams({ text: 'Hi community!' }));
```

### `channel.sendMediaMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Send a media message
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Media messages (images, files, voice) are uploaded to the file server first, then sent as a message containing the remote URL. Use the `Helper` factory methods to create the parameter object for each media type.

Example excerpt:

```ts
import { DirectChannel, Helper } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

// Use the factory method to build SendImageMessageParams
const result = await Helper.createSendImageMessageParams(file); // file: File object from <input type="file">
if (!result.isOk) {
  console.log('Failed to prepare image params. Code:', result.code);
  return;
}

const params = result.data;
params.onUploadProgress = (progress, msg) => {
  console.log('Upload progress:', progress); // 0–100
};
params.onUploadComplete = (remoteUrl, msg) => {
  console.log('Upload complete:', remoteUrl);
};
params.onUploadError = (code, msg) => {
  console.log('Upload failed. Code:', code);
};

const { code, data } = await channel.sendMediaMessage(params);
if (code === 0) {
  console.log('Media message sent:', data);
}
```

### `channel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Send a text message
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { DirectChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new DirectChannel('<target-user-id>');

const params = new SendTextMessageParams({ text: 'Hello!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `groupChannel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Send to different channel types
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import {
  GroupChannel,
  OpenChannel,
  CommunitySubChannel,
  SendTextMessageParams,
} from '@nexconn/chat';

// Send to a group channel
const groupChannel = new GroupChannel('<group-id>');
await groupChannel.sendMessage(new SendTextMessageParams({ text: 'Hi group!' }));

// Send to an open channel
const openChannel = new OpenChannel('<open-channel-id>');
await openChannel.sendMessage(new SendTextMessageParams({ text: 'Hi open channel!' }));

// Send to a community subchannel
const subChannel = new CommunitySubChannel('<community-id>', '<subchannel-id>');
await subChannel.sendMessage(new SendTextMessageParams({ text: 'Hi community!' }));
```

### `openChannel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Send to different channel types
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import {
  GroupChannel,
  OpenChannel,
  CommunitySubChannel,
  SendTextMessageParams,
} from '@nexconn/chat';

// Send to a group channel
const groupChannel = new GroupChannel('<group-id>');
await groupChannel.sendMessage(new SendTextMessageParams({ text: 'Hi group!' }));

// Send to an open channel
const openChannel = new OpenChannel('<open-channel-id>');
await openChannel.sendMessage(new SendTextMessageParams({ text: 'Hi open channel!' }));

// Send to a community subchannel
const subChannel = new CommunitySubChannel('<community-id>', '<subchannel-id>');
await subChannel.sendMessage(new SendTextMessageParams({ text: 'Hi community!' }));
```

### `subChannel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/send.md`
- Document / heading: Send a message / Send to different channel types
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import {
  GroupChannel,
  OpenChannel,
  CommunitySubChannel,
  SendTextMessageParams,
} from '@nexconn/chat';

// Send to a group channel
const groupChannel = new GroupChannel('<group-id>');
await groupChannel.sendMessage(new SendTextMessageParams({ text: 'Hi group!' }));

// Send to an open channel
const openChannel = new OpenChannel('<open-channel-id>');
await openChannel.sendMessage(new SendTextMessageParams({ text: 'Hi open channel!' }));

// Send to a community subchannel
const subChannel = new CommunitySubChannel('<community-id>', '<subchannel-id>');
await subChannel.sendMessage(new SendTextMessageParams({ text: 'Hi community!' }));
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/stream-msg.md`
- Document / heading: Receive streaming messages / Receive streaming messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a listener to handle streaming message updates:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('stream-handler', new MessageHandler({
  onStreamMessageRequestInit({ messageId }) {
    // Called when a new streaming message begins
    console.log('Streaming started for message:', messageId);
  },
  onStreamMessageRequestDelta({ messageId, chunkInfo }) {
    // Called for each incremental chunk
    console.log('Chunk received:', chunkInfo.content);
    console.log('Full content so far:', chunkInfo.messageContent);
  },
  onStreamMessageRequestComplete({ messageId, code }) {
    // Called when the stream is complete
    console.log('Streaming complete for message:', messageId, 'Code:', code);
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/stream-msg.md`
- Document / heading: Receive streaming messages / Receive streaming messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a listener to handle streaming message updates:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('stream-handler', new MessageHandler({
  onStreamMessageRequestInit({ messageId }) {
    // Called when a new streaming message begins
    console.log('Streaming started for message:', messageId);
  },
  onStreamMessageRequestDelta({ messageId, chunkInfo }) {
    // Called for each incremental chunk
    console.log('Chunk received:', chunkInfo.content);
    console.log('Full content so far:', chunkInfo.messageContent);
  },
  onStreamMessageRequestComplete({ messageId, code }) {
    // Called when the stream is complete
    console.log('Streaming complete for message:', messageId, 'Code:', code);
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `message/stream-msg.md`
- Document / heading: Receive streaming messages / Receive streaming messages
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a listener to handle streaming message updates:

Example excerpt:

```ts
import { NCEngine, MessageHandler } from '@nexconn/chat';

NCEngine.addMessageHandler('stream-handler', new MessageHandler({
  onStreamMessageRequestInit({ messageId }) {
    // Called when a new streaming message begins
    console.log('Streaming started for message:', messageId);
  },
  onStreamMessageRequestDelta({ messageId, chunkInfo }) {
    // Called for each incremental chunk
    console.log('Chunk received:', chunkInfo.content);
    console.log('Full content so far:', chunkInfo.messageContent);
  },
  onStreamMessageRequestComplete({ messageId, code }) {
    // Called when the stream is complete
    console.log('Streaming complete for message:', messageId, 'Code:', code);
  },
}));
```

### `StreamMessageDeltaEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `message/stream-msg.md`
- Document / heading: Receive streaming messages / StreamMessageRequestChunkInfo` fields
- Browser UAT: `unknown`
- Confidence: `low`
- Summary: The parent `StreamMessageDeltaEvent` also includes `messageId` for the streaming message.

### `onStreamMessageRequestComplete`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `message/stream-msg.md`
- Document / heading: Receive streaming messages / StreamMessageRequestChunkInfo` fields
- Browser UAT: `unknown`
- Confidence: `low`
- Summary: The parent `StreamMessageDeltaEvent` also includes `messageId` for the streaming message.

## moderation

### `MessageBlockedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `moderation/sensitive.md`
- Document / heading: Profanity filter callback / Client-side moderation callback
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive blocked message events:

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageBlockedEvent } from '@nexconn/chat';

NCEngine.addMessageHandler('moderation-handler', new MessageHandler({
  onMessageBlocked(event: MessageBlockedEvent): void {
    console.log('Message blocked:', event.info);
    // Show the user that their message was blocked
  },
}));
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `moderation/sensitive.md`
- Document / heading: Profanity filter callback / Client-side moderation callback
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive blocked message events:

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageBlockedEvent } from '@nexconn/chat';

NCEngine.addMessageHandler('moderation-handler', new MessageHandler({
  onMessageBlocked(event: MessageBlockedEvent): void {
    console.log('Message blocked:', event.info);
    // Show the user that their message was blocked
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `moderation/sensitive.md`
- Document / heading: Profanity filter callback / Client-side moderation callback
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive blocked message events:

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageBlockedEvent } from '@nexconn/chat';

NCEngine.addMessageHandler('moderation-handler', new MessageHandler({
  onMessageBlocked(event: MessageBlockedEvent): void {
    console.log('Message blocked:', event.info);
    // Show the user that their message was blocked
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `moderation/sensitive.md`
- Document / heading: Profanity filter callback / Client-side moderation callback
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `MessageHandler` to receive blocked message events:

Example excerpt:

```ts
import { NCEngine, MessageHandler, MessageBlockedEvent } from '@nexconn/chat';

NCEngine.addMessageHandler('moderation-handler', new MessageHandler({
  onMessageBlocked(event: MessageBlockedEvent): void {
    console.log('Message blocked:', event.info);
    // Show the user that their message was blocked
  },
}));
```

## notification

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `notification/do-not-disturb.md`
- Document / heading: Set global do not disturb / Set the DND time window and level
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: For permanent 24-hour DND, set `startTime` to `00:00:00` and `spanMinutes` to `1439`.

Example excerpt:

```ts
import { NCEngine, NoDisturbTimeLevel } from '@nexconn/chat';

NCEngine.setNoDisturbTime({
  startTime: '21:00:00', // Start time in HH:mm:ss format
  spanMinutes: 1400,     // Duration in minutes
  level: NoDisturbTimeLevel.DEFAULT,
  // timezone: 'Asia/Shanghai' // Optional timezone
}).then((res) => {
  console.log('DND set. Code:', res.code);
});
```

### `NCEngine.setNoDisturbTime`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `notification/do-not-disturb.md`
- Document / heading: Set global do not disturb / Set the DND time window and level
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: For permanent 24-hour DND, set `startTime` to `00:00:00` and `spanMinutes` to `1439`.

Example excerpt:

```ts
import { NCEngine, NoDisturbTimeLevel } from '@nexconn/chat';

NCEngine.setNoDisturbTime({
  startTime: '21:00:00', // Start time in HH:mm:ss format
  spanMinutes: 1400,     // Duration in minutes
  level: NoDisturbTimeLevel.DEFAULT,
  // timezone: 'Asia/Shanghai' // Optional timezone
}).then((res) => {
  console.log('DND set. Code:', res.code);
});
```

### `NoDisturbTimeLevel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `notification/do-not-disturb.md`
- Document / heading: Set global do not disturb / Set the DND time window and level
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: For permanent 24-hour DND, set `startTime` to `00:00:00` and `spanMinutes` to `1439`.

Example excerpt:

```ts
import { NCEngine, NoDisturbTimeLevel } from '@nexconn/chat';

NCEngine.setNoDisturbTime({
  startTime: '21:00:00', // Start time in HH:mm:ss format
  spanMinutes: 1400,     // Duration in minutes
  level: NoDisturbTimeLevel.DEFAULT,
  // timezone: 'Asia/Shanghai' // Optional timezone
}).then((res) => {
  console.log('DND set. Code:', res.code);
});
```

### `NoDisturbTimeLevel.DEFAULT`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `notification/do-not-disturb.md`
- Document / heading: Set global do not disturb / Set the DND time window and level
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: For permanent 24-hour DND, set `startTime` to `00:00:00` and `spanMinutes` to `1439`.

Example excerpt:

```ts
import { NCEngine, NoDisturbTimeLevel } from '@nexconn/chat';

NCEngine.setNoDisturbTime({
  startTime: '21:00:00', // Start time in HH:mm:ss format
  spanMinutes: 1400,     // Duration in minutes
  level: NoDisturbTimeLevel.DEFAULT,
  // timezone: 'Asia/Shanghai' // Optional timezone
}).then((res) => {
  console.log('DND set. Code:', res.code);
});
```

### `NoDisturbTimeLevel.MENTION`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `notification/do-not-disturb.md`
- Document / heading: Set global do not disturb / Set the DND time window and level
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: For permanent 24-hour DND, set `startTime` to `00:00:00` and `spanMinutes` to `1439`.

Example excerpt:

```ts
import { NCEngine, NoDisturbTimeLevel } from '@nexconn/chat';

NCEngine.setNoDisturbTime({
  startTime: '21:00:00', // Start time in HH:mm:ss format
  spanMinutes: 1400,     // Duration in minutes
  level: NoDisturbTimeLevel.DEFAULT,
  // timezone: 'Asia/Shanghai' // Optional timezone
}).then((res) => {
  console.log('DND set. Code:', res.code);
});
```

### `NoDisturbTimeLevel.MUTED`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `notification/do-not-disturb.md`
- Document / heading: Set global do not disturb / Set the DND time window and level
- Browser UAT: `unknown`
- Confidence: `medium`
- Summary: For permanent 24-hour DND, set `startTime` to `00:00:00` and `spanMinutes` to `1439`.

Example excerpt:

```ts
import { NCEngine, NoDisturbTimeLevel } from '@nexconn/chat';

NCEngine.setNoDisturbTime({
  startTime: '21:00:00', // Start time in HH:mm:ss format
  spanMinutes: 1400,     // Duration in minutes
  level: NoDisturbTimeLevel.DEFAULT,
  // timezone: 'Asia/Shanghai' // Optional timezone
}).then((res) => {
  console.log('DND set. Code:', res.code);
});
```

## open-channel

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/get-history-messages.md`
- Document / heading: Get open channel message history / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Call `query.loadNextPage()` again to fetch the next page.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelId` | `string` | Yes | The open channel ID |
| `pageSize` | `number` | No | Number of messages per page. Default: `20`. |
| `isAscending` | `boolean` | No | `false` for newest first, `true` for oldest first. Default: `false`. |
| `startTime` | `number` | No | Unix timestamp. `0` fetches from the most recent. |

Example excerpt:

```ts
import { OpenChannel } from '@nexconn/chat';

const query = OpenChannel.createOpenChannelMessagesQuery({
  channelId: '<open-channel-id>',
  pageSize: 20,
  isAscending: false, // false: newest first (default), true: oldest first
  startTime: 0,       // Unix timestamp; 0 = start from the latest
});

const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `OpenChannel.createOpenChannelMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/get-history-messages.md`
- Document / heading: Get open channel message history / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Call `query.loadNextPage()` again to fetch the next page.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelId` | `string` | Yes | The open channel ID |
| `pageSize` | `number` | No | Number of messages per page. Default: `20`. |
| `isAscending` | `boolean` | No | `false` for newest first, `true` for oldest first. Default: `false`. |
| `startTime` | `number` | No | Unix timestamp. `0` fetches from the most recent. |

Example excerpt:

```ts
import { OpenChannel } from '@nexconn/chat';

const query = OpenChannel.createOpenChannelMessagesQuery({
  channelId: '<open-channel-id>',
  pageSize: 20,
  isAscending: false, // false: newest first (default), true: oldest first
  startTime: 0,       // Unix timestamp; 0 = start from the latest
});

const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/get-history-messages.md`
- Document / heading: Get open channel message history / Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Call `query.loadNextPage()` again to fetch the next page.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `channelId` | `string` | Yes | The open channel ID |
| `pageSize` | `number` | No | Number of messages per page. Default: `20`. |
| `isAscending` | `boolean` | No | `false` for newest first, `true` for oldest first. Default: `false`. |
| `startTime` | `number` | No | Unix timestamp. `0` fetches from the most recent. |

Example excerpt:

```ts
import { OpenChannel } from '@nexconn/chat';

const query = OpenChannel.createOpenChannelMessagesQuery({
  channelId: '<open-channel-id>',
  pageSize: 20,
  isAscending: false, // false: newest first (default), true: oldest first
  startTime: 0,       // Unix timestamp; 0 = start from the latest
});

const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/get-open-channel-info.md`
- Document / heading: Get open channel info / Get open channel info when joining
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Call `enterChannel()` to join the open channel. The result contains channel information:

Example excerpt:

```ts
import { OpenChannel } from '@nexconn/chat';

const channel = new OpenChannel('<open-channel-id>');
const result = await channel.enterChannel({ messageCount: 20 });
if (result.isOk) {
  console.log('Member count:', result.data.participantCount);
  console.log('Joined at:', result.data.enterTime);
  console.log('Channel created at:', result.data.createTime);
  console.log('Channel muted:', result.data.isAllChannelMuted);
  console.log('Current user muted:', result.data.isCurrentUserMuted);
  console.log('Current channel mute status:', result.data.isCurrentChannelMuted);
  console.log('Current user in allowlist:', result.data.isCurrentChannelInAllowlist);
}
```

### `channel.enterChannel`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/get-open-channel-info.md`
- Document / heading: Get open channel info / Get open channel info when joining
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Call `enterChannel()` to join the open channel. The result contains channel information:

Example excerpt:

```ts
import { OpenChannel } from '@nexconn/chat';

const channel = new OpenChannel('<open-channel-id>');
const result = await channel.enterChannel({ messageCount: 20 });
if (result.isOk) {
  console.log('Member count:', result.data.participantCount);
  console.log('Joined at:', result.data.enterTime);
  console.log('Channel created at:', result.data.createTime);
  console.log('Channel muted:', result.data.isAllChannelMuted);
  console.log('Current user muted:', result.data.isCurrentUserMuted);
  console.log('Current channel mute status:', result.data.isCurrentChannelMuted);
  console.log('Current user in allowlist:', result.data.isCurrentChannelInAllowlist);
}
```

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/join.md`
- Document / heading: Join an open channel / Join an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: `enterChannel()` returns `Promise<NCResult<OpenChannelEnterResponseInfo>>`.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageCount` | `number` | Yes | Number of recent messages to fetch when joining. |
| `extra` | `string` | No | Optional business context data to send with the enter request. |

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `isOk` | `boolean` | Whether the enter request succeeded. |
| `code` | `number` | Status code. `0` means success. |
| `data` | `OpenChannelEnterResponseInfo \| undefined` | Open channel info returned after a successful join. |

Example excerpt:

```ts
import { OpenChannel } from '@nexconn/chat';

const channel = new OpenChannel('<existing-open-channel-id>');
const result = await channel.enterChannel({
  messageCount: 10,
  extra: 'source=campaign',
});
if (result.isOk) {
  console.log('Joined open channel:', result.data.participantCount);
  console.log('Joined at:', result.data.enterTime);
} else {
  console.log('Join failed. Code:', result.code);
}
```

### `channel.enterChannel`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/join.md`
- Document / heading: Join an open channel / Join an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: `enterChannel()` returns `Promise<NCResult<OpenChannelEnterResponseInfo>>`.

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `messageCount` | `number` | Yes | Number of recent messages to fetch when joining. |
| `extra` | `string` | No | Optional business context data to send with the enter request. |

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `isOk` | `boolean` | Whether the enter request succeeded. |
| `code` | `number` | Status code. `0` means success. |
| `data` | `OpenChannelEnterResponseInfo \| undefined` | Open channel info returned after a successful join. |

Example excerpt:

```ts
import { OpenChannel } from '@nexconn/chat';

const channel = new OpenChannel('<existing-open-channel-id>');
const result = await channel.enterChannel({
  messageCount: 10,
  extra: 'source=campaign',
});
if (result.isOk) {
  console.log('Joined open channel:', result.data.participantCount);
  console.log('Joined at:', result.data.enterTime);
} else {
  console.log('Join failed. Code:', result.code);
}
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `NCEngine.addOpenChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `NCEngine.removeOpenChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `OpenChannelDestroyedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `OpenChannelEnterFailedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `OpenChannelEnteredEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `OpenChannelExitedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `OpenChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `OpenChannelMetadataChangedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `OpenChannelMetadataSyncedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `OpenChannelNotifyMultiLoginSyncEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `OpenChannelParticipantBannedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `OpenChannelParticipantChangedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `OpenChannelParticipantMutedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Register an open channel event handler
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Remove the handler when it is no longer needed:

Example excerpt:

```ts
import {
  NCEngine,
  OpenChannelHandler,
  OpenChannelEnteredEvent,
  OpenChannelEnterFailedEvent,
  OpenChannelExitedEvent,
  OpenChannelDestroyedEvent,
  OpenChannelMetadataChangedEvent,
  OpenChannelMetadataSyncedEvent,
  OpenChannelParticipantChangedEvent,
  OpenChannelParticipantMutedEvent,
  OpenChannelParticipantBannedEvent,
  OpenChannelNotifyMultiLoginSyncEvent,
} from '@nexconn/chat';

NCEngine.addOpenChannelHandler('open-channel-handler', new OpenChannelHandler({
  onEntered(event: OpenChannelEnteredEvent): void {
    console.log('Joined open channel:', event.channelId, event.response);
  },
  onEnterFailed(event: OpenChannelEnterFailedEvent): void {
    console.log('Failed to join open channel:', event.channelId, 'code:', event.code);
  },
  onExited(event: OpenChannelExitedEvent): void {
    console.log('Left open channel:', event.channelId);
  },
  onChannelDestroyed(event: OpenChannelDestroyedEvent): void {
    console.log('Open channel destroyed:', event.channelId);
  },
  onMetadataChanged(event: OpenChannelMetadataChangedEvent): void {
    console.log('Open channel metadata changed:', event.changeInfo);
  },
  onMetadataSynced(event: OpenChannelMetadataSyncedEvent): void {
    console.log('Open channel metadata synced:', event.channelId);
  },
  onParticipantChanged(event: OpenChannelParticipantChangedEvent): void {
    console.log('Member joined or left:', event.actions);
  },
  onParticipantMuted(event: OpenChannelParticipantMutedEvent): void {
    console.log('Member muted:', event.info);
  },
  onParticipantBanned(event: OpenChannelParticipantBannedEvent): void {
    console.log('Member kicked:', event.info);
  },
  onNotifyMultiLoginSync(event: OpenChannelNotifyMultiLoginSyncEvent): void {
    console.log('Multi-device open channel sync:', event
// ... truncated
```

### `onChannelDestroyed`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Open channel events
- Browser UAT: `requires-auth`
- Confidence: `low`

### `onEnterFailed`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Open channel events
- Browser UAT: `requires-auth`
- Confidence: `low`

### `onEntered`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Open channel events
- Browser UAT: `requires-auth`
- Confidence: `low`

### `onExited`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Open channel events
- Browser UAT: `requires-auth`
- Confidence: `low`

### `onMetadataChanged`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Open channel events
- Browser UAT: `requires-auth`
- Confidence: `low`

### `onMetadataSynced`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Open channel events
- Browser UAT: `requires-auth`
- Confidence: `low`

### `onNotifyMultiLoginSync`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Open channel events
- Browser UAT: `requires-auth`
- Confidence: `low`

### `onParticipantBanned`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Open channel events
- Browser UAT: `requires-auth`
- Confidence: `low`

### `onParticipantChanged`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Open channel events
- Browser UAT: `requires-auth`
- Confidence: `low`

### `onParticipantMuted`

- Package: `@nexconn/chat`
- Kind: `event-callback`
- Source: `open-channel/monitor-events.md`
- Document / heading: Monitor open channel events / Open channel events
- Browser UAT: `requires-auth`
- Confidence: `low`

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/open-channel-kv.md`
- Document / heading: Open channel metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register an `OpenChannelHandler` to receive metadata change events:

Example excerpt:

```ts
import { NCEngine, OpenChannelHandler } from '@nexconn/chat';

NCEngine.addOpenChannelHandler('kv-handler', new OpenChannelHandler({
  onMetadataChanged({ changeInfo }) {
    console.log('Open channel metadata changed:', changeInfo);
  },
  onMetadataSynced({ channelId }) {
    console.log('Metadata sync completed for channel:', channelId);
  },
}));
```

### `NCEngine.addOpenChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/open-channel-kv.md`
- Document / heading: Open channel metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register an `OpenChannelHandler` to receive metadata change events:

Example excerpt:

```ts
import { NCEngine, OpenChannelHandler } from '@nexconn/chat';

NCEngine.addOpenChannelHandler('kv-handler', new OpenChannelHandler({
  onMetadataChanged({ changeInfo }) {
    console.log('Open channel metadata changed:', changeInfo);
  },
  onMetadataSynced({ channelId }) {
    console.log('Metadata sync completed for channel:', channelId);
  },
}));
```

### `NCEngine.removeOpenChannelHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/open-channel-kv.md`
- Document / heading: Open channel metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register an `OpenChannelHandler` to receive metadata change events:

Example excerpt:

```ts
import { NCEngine, OpenChannelHandler } from '@nexconn/chat';

NCEngine.addOpenChannelHandler('kv-handler', new OpenChannelHandler({
  onMetadataChanged({ changeInfo }) {
    console.log('Open channel metadata changed:', changeInfo);
  },
  onMetadataSynced({ channelId }) {
    console.log('Metadata sync completed for channel:', channelId);
  },
}));
```

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/open-channel-kv.md`
- Document / heading: Open channel metadata / Set key-value pairs
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { OpenChannel } from '@nexconn/chat';

const channel = new OpenChannel('<open-channel-id>');
const { code } = await channel.setMetadata({
  metadata: {
    room_status: 'live',
    host: 'user123',
  },
  deleteWhenLeft: false, // Whether to delete these keys when the user leaves
  overwrite: true,       // Whether to overwrite keys set by other users
});
if (code === 0) {
  console.log('Metadata set successfully');
}
```

### `OpenChannelHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/open-channel-kv.md`
- Document / heading: Open channel metadata / Listen for metadata changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register an `OpenChannelHandler` to receive metadata change events:

Example excerpt:

```ts
import { NCEngine, OpenChannelHandler } from '@nexconn/chat';

NCEngine.addOpenChannelHandler('kv-handler', new OpenChannelHandler({
  onMetadataChanged({ changeInfo }) {
    console.log('Open channel metadata changed:', changeInfo);
  },
  onMetadataSynced({ channelId }) {
    console.log('Metadata sync completed for channel:', channelId);
  },
}));
```

### `channel.deleteMetadata`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/open-channel-kv.md`
- Document / heading: Open channel metadata / Delete key-value pairs
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await channel.deleteMetadata({
  keys: ['room_status'],
});
if (code === 0) {
  console.log('Metadata key removed');
}
```

### `channel.getMetadata`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/open-channel-kv.md`
- Document / heading: Open channel metadata / Get key-value pairs
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Retrieve a specific key, or all keys if no key is provided:

Example excerpt:

```ts
// Get a specific key
const { code, data } = await channel.getMetadata('room_status');
if (code === 0) {
  console.log('Value:', data);
}

// Get all keys
const { code: allCode, data: allData } = await channel.getMetadata();
if (allCode === 0) {
  console.log('All metadata pairs:', allData);
}
```

### `channel.setMetadata`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/open-channel-kv.md`
- Document / heading: Open channel metadata / Set key-value pairs
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
import { OpenChannel } from '@nexconn/chat';

const channel = new OpenChannel('<open-channel-id>');
const { code } = await channel.setMetadata({
  metadata: {
    room_status: 'live',
    host: 'user123',
  },
  deleteWhenLeft: false, // Whether to delete these keys when the user leaves
  overwrite: true,       // Whether to overwrite keys set by other users
});
if (code === 0) {
  console.log('Metadata set successfully');
}
```

### `AreaCode`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 2: Initialize the SDK
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Import the required modules and initialize with your App Key. Call initialization **only once** during the app lifecycle. Use `areaCode` to select your data center region (defaults to Singapore).

Example excerpt:

```ts
import {
  NCEngine,
  AreaCode,
  OpenChannel,
  MessageType,
  TextMessageContent,
  ImageMessageContent,
  Message,
  MessageHandler,
} from '@nexconn/chat';

NCEngine.initialize({ appKey: '<Your-AppKey>', areaCode: AreaCode.SG });
```

### `Helper`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 6: Send messages
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **Send a text message:**

Example excerpt:

```ts
import { OpenChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new OpenChannel('my-open-channel');

const params = new SendTextMessageParams({ text: 'Hello, open channel!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `Helper.createSendImageMessageParams`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 6: Send messages
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **Send a text message:**

Example excerpt:

```ts
import { OpenChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new OpenChannel('my-open-channel');

const params = new SendTextMessageParams({ text: 'Hello, open channel!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `ImageMessageContent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 2: Initialize the SDK
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Import the required modules and initialize with your App Key. Call initialization **only once** during the app lifecycle. Use `areaCode` to select your data center region (defaults to Singapore).

Example excerpt:

```ts
import {
  NCEngine,
  AreaCode,
  OpenChannel,
  MessageType,
  TextMessageContent,
  ImageMessageContent,
  Message,
  MessageHandler,
} from '@nexconn/chat';

NCEngine.initialize({ appKey: '<Your-AppKey>', areaCode: AreaCode.SG });
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 2: Initialize the SDK
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Import the required modules and initialize with your App Key. Call initialization **only once** during the app lifecycle. Use `areaCode` to select your data center region (defaults to Singapore).

Example excerpt:

```ts
import {
  NCEngine,
  AreaCode,
  OpenChannel,
  MessageType,
  TextMessageContent,
  ImageMessageContent,
  Message,
  MessageHandler,
} from '@nexconn/chat';

NCEngine.initialize({ appKey: '<Your-AppKey>', areaCode: AreaCode.SG });
```

### `Message`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 8: Recall a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: To remove a message for all participants, use `deleteMessageForAll` with the `Message` object:

Example excerpt:

```ts
const channel = new OpenChannel('my-open-channel');

// First retrieve the message object from history
const query = OpenChannel.createOpenChannelMessagesQuery({
  channelId: 'my-open-channel',
  pageSize: 10,
  isAscending: false,
  startTime: 0,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0 && page.data.length > 0) {
  const { code: recallCode } = await channel.deleteMessageForAll(page.data[0]);
  if (recallCode === 0) {
    console.log('Message recalled');
  }
}
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 2: Initialize the SDK
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Import the required modules and initialize with your App Key. Call initialization **only once** during the app lifecycle. Use `areaCode` to select your data center region (defaults to Singapore).

Example excerpt:

```ts
import {
  NCEngine,
  AreaCode,
  OpenChannel,
  MessageType,
  TextMessageContent,
  ImageMessageContent,
  Message,
  MessageHandler,
} from '@nexconn/chat';

NCEngine.initialize({ appKey: '<Your-AppKey>', areaCode: AreaCode.SG });
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 3: Add a message listener
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Register a message listener to receive incoming messages. Call `addMessageHandler` before connecting. You can register multiple listeners with different `uniqueId` values.

Example excerpt:

```ts
NCEngine.addMessageHandler('open-channel-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('Messages received:', messages);
  },
}));
```

### `MessageHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Appendix: Implement likes in an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use a custom message type to implement a like feature.

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

    NCEngine.registerCustomMessages([{
      messageType: 'Xapp:Chatroom:Like',
      isPersited: true,
      isCounted: true,
    }]);
```

### `MessageType`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 2: Initialize the SDK
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Import the required modules and initialize with your App Key. Call initialization **only once** during the app lifecycle. Use `areaCode` to select your data center region (defaults to Singapore).

Example excerpt:

```ts
import {
  NCEngine,
  AreaCode,
  OpenChannel,
  MessageType,
  TextMessageContent,
  ImageMessageContent,
  Message,
  MessageHandler,
} from '@nexconn/chat';

NCEngine.initialize({ appKey: '<Your-AppKey>', areaCode: AreaCode.SG });
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 2: Initialize the SDK
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Import the required modules and initialize with your App Key. Call initialization **only once** during the app lifecycle. Use `areaCode` to select your data center region (defaults to Singapore).

Example excerpt:

```ts
import {
  NCEngine,
  AreaCode,
  OpenChannel,
  MessageType,
  TextMessageContent,
  ImageMessageContent,
  Message,
  MessageHandler,
} from '@nexconn/chat';

NCEngine.initialize({ appKey: '<Your-AppKey>', areaCode: AreaCode.SG });
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Appendix: Implement likes in an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use a custom message type to implement a like feature.

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

    NCEngine.registerCustomMessages([{
      messageType: 'Xapp:Chatroom:Like',
      isPersited: true,
      isCounted: true,
    }]);
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 3: Add a message listener
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Register a message listener to receive incoming messages. Call `addMessageHandler` before connecting. You can register multiple listeners with different `uniqueId` values.

Example excerpt:

```ts
NCEngine.addMessageHandler('open-channel-handler', new MessageHandler({
  onMessageReceived({ messages }) {
    console.log('Messages received:', messages);
  },
}));
```

### `NCEngine.addMessageHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Appendix: Implement likes in an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use a custom message type to implement a like feature.

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

    NCEngine.registerCustomMessages([{
      messageType: 'Xapp:Chatroom:Like',
      isPersited: true,
      isCounted: true,
    }]);
```

### `NCEngine.connect`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 4: Connect to the chat server
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: The client SDK does not provide a token API. Your app server must call the Server API to register a user and obtain an access token.

Example excerpt:

```ts
NCEngine.connect({ token: '<Your-Token>' }).then((res) => {
  if (res.code === 0) {
    console.log('Connected. User ID:', res.data?.userId);
  } else {
    console.warn('Connection failed. Code:', res.code);
  }
});
```

### `NCEngine.initialize`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 2: Initialize the SDK
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Import the required modules and initialize with your App Key. Call initialization **only once** during the app lifecycle. Use `areaCode` to select your data center region (defaults to Singapore).

Example excerpt:

```ts
import {
  NCEngine,
  AreaCode,
  OpenChannel,
  MessageType,
  TextMessageContent,
  ImageMessageContent,
  Message,
  MessageHandler,
} from '@nexconn/chat';

NCEngine.initialize({ appKey: '<Your-AppKey>', areaCode: AreaCode.SG });
```

### `NCEngine.registerCustomMessages`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Appendix: Implement likes in an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use a custom message type to implement a like feature.

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

    NCEngine.registerCustomMessages([{
      messageType: 'Xapp:Chatroom:Like',
      isPersited: true,
      isCounted: true,
    }]);
```

### `Nonce`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 4: Connect to the chat server
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: The client SDK does not provide a token API. Your app server must call the Server API to register a user and obtain an access token.

Example excerpt:

```ts
NCEngine.connect({ token: '<Your-Token>' }).then((res) => {
  if (res.code === 0) {
    console.log('Connected. User ID:', res.data?.userId);
  } else {
    console.warn('Connection failed. Code:', res.code);
  }
});
```

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 2: Initialize the SDK
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Import the required modules and initialize with your App Key. Call initialization **only once** during the app lifecycle. Use `areaCode` to select your data center region (defaults to Singapore).

Example excerpt:

```ts
import {
  NCEngine,
  AreaCode,
  OpenChannel,
  MessageType,
  TextMessageContent,
  ImageMessageContent,
  Message,
  MessageHandler,
} from '@nexconn/chat';

NCEngine.initialize({ appKey: '<Your-AppKey>', areaCode: AreaCode.SG });
```

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 5: Join an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Users must join an open channel before sending or receiving messages.

Example excerpt:

```ts
const channelId = 'my-open-channel';
const channel = new OpenChannel(channelId);

const { code, data } = await channel.enterChannel({
  messageCount: 0, // Number of historical messages to fetch on join (0 = none)
});
if (code === 0) {
  console.log('Joined open channel:', data);
} else {
  console.log('Join failed. Code:', code);
}
```

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 6: Send messages
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **Send a text message:**

Example excerpt:

```ts
import { OpenChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new OpenChannel('my-open-channel');

const params = new SendTextMessageParams({ text: 'Hello, open channel!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 8: Recall a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: To remove a message for all participants, use `deleteMessageForAll` with the `Message` object:

Example excerpt:

```ts
const channel = new OpenChannel('my-open-channel');

// First retrieve the message object from history
const query = OpenChannel.createOpenChannelMessagesQuery({
  channelId: 'my-open-channel',
  pageSize: 10,
  isAscending: false,
  startTime: 0,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0 && page.data.length > 0) {
  const { code: recallCode } = await channel.deleteMessageForAll(page.data[0]);
  if (recallCode === 0) {
    console.log('Message recalled');
  }
}
```

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Appendix: Implement likes in an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use a custom message type to implement a like feature.

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

    NCEngine.registerCustomMessages([{
      messageType: 'Xapp:Chatroom:Like',
      isPersited: true,
      isCounted: true,
    }]);
```

### `OpenChannel.createOpenChannelMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 7: Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Enable **Open Channel Cloud Storage** to store open channel messages on the server.

Example excerpt:

```ts
const query = OpenChannel.createOpenChannelMessagesQuery({
  channelId: 'my-open-channel',
  pageSize: 10,
  isAscending: false, // false: newest first, true: oldest first
  startTime: 0,       // Unix timestamp; 0 = start from the latest
});

const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `OpenChannel.createOpenChannelMessagesQuery`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 8: Recall a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: To remove a message for all participants, use `deleteMessageForAll` with the `Message` object:

Example excerpt:

```ts
const channel = new OpenChannel('my-open-channel');

// First retrieve the message object from history
const query = OpenChannel.createOpenChannelMessagesQuery({
  channelId: 'my-open-channel',
  pageSize: 10,
  isAscending: false,
  startTime: 0,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0 && page.data.length > 0) {
  const { code: recallCode } = await channel.deleteMessageForAll(page.data[0]);
  if (recallCode === 0) {
    console.log('Message recalled');
  }
}
```

### `SendMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Appendix: Implement likes in an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use a custom message type to implement a like feature.

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

    NCEngine.registerCustomMessages([{
      messageType: 'Xapp:Chatroom:Like',
      isPersited: true,
      isCounted: true,
    }]);
```

### `SendTextMessageParams`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 6: Send messages
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **Send a text message:**

Example excerpt:

```ts
import { OpenChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new OpenChannel('my-open-channel');

const params = new SendTextMessageParams({ text: 'Hello, open channel!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `Signature`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 4: Connect to the chat server
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: The client SDK does not provide a token API. Your app server must call the Server API to register a user and obtain an access token.

Example excerpt:

```ts
NCEngine.connect({ token: '<Your-Token>' }).then((res) => {
  if (res.code === 0) {
    console.log('Connected. User ID:', res.data?.userId);
  } else {
    console.warn('Connection failed. Code:', res.code);
  }
});
```

### `TextMessageContent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 2: Initialize the SDK
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Import the required modules and initialize with your App Key. Call initialization **only once** during the app lifecycle. Use `areaCode` to select your data center region (defaults to Singapore).

Example excerpt:

```ts
import {
  NCEngine,
  AreaCode,
  OpenChannel,
  MessageType,
  TextMessageContent,
  ImageMessageContent,
  Message,
  MessageHandler,
} from '@nexconn/chat';

NCEngine.initialize({ appKey: '<Your-AppKey>', areaCode: AreaCode.SG });
```

### `Timestamp`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 4: Connect to the chat server
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: The client SDK does not provide a token API. Your app server must call the Server API to register a user and obtain an access token.

Example excerpt:

```ts
NCEngine.connect({ token: '<Your-Token>' }).then((res) => {
  if (res.code === 0) {
    console.log('Connected. User ID:', res.data?.userId);
  } else {
    console.warn('Connection failed. Code:', res.code);
  }
});
```

### `Use`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 2: Initialize the SDK
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Import the required modules and initialize with your App Key. Call initialization **only once** during the app lifecycle. Use `areaCode` to select your data center region (defaults to Singapore).

Example excerpt:

```ts
import {
  NCEngine,
  AreaCode,
  OpenChannel,
  MessageType,
  TextMessageContent,
  ImageMessageContent,
  Message,
  MessageHandler,
} from '@nexconn/chat';

NCEngine.initialize({ appKey: '<Your-AppKey>', areaCode: AreaCode.SG });
```

### `channel.deleteMessageForAll`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 8: Recall a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: To remove a message for all participants, use `deleteMessageForAll` with the `Message` object:

Example excerpt:

```ts
const channel = new OpenChannel('my-open-channel');

// First retrieve the message object from history
const query = OpenChannel.createOpenChannelMessagesQuery({
  channelId: 'my-open-channel',
  pageSize: 10,
  isAscending: false,
  startTime: 0,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0 && page.data.length > 0) {
  const { code: recallCode } = await channel.deleteMessageForAll(page.data[0]);
  if (recallCode === 0) {
    console.log('Message recalled');
  }
}
```

### `channel.enterChannel`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 5: Join an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Users must join an open channel before sending or receiving messages.

Example excerpt:

```ts
const channelId = 'my-open-channel';
const channel = new OpenChannel(channelId);

const { code, data } = await channel.enterChannel({
  messageCount: 0, // Number of historical messages to fetch on join (0 = none)
});
if (code === 0) {
  console.log('Joined open channel:', data);
} else {
  console.log('Join failed. Code:', code);
}
```

### `channel.sendMediaMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 6: Send messages
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **Send a text message:**

Example excerpt:

```ts
import { OpenChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new OpenChannel('my-open-channel');

const params = new SendTextMessageParams({ text: 'Hello, open channel!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `channel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 6: Send messages
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: **Send a text message:**

Example excerpt:

```ts
import { OpenChannel, SendTextMessageParams } from '@nexconn/chat';

const channel = new OpenChannel('my-open-channel');

const params = new SendTextMessageParams({ text: 'Hello, open channel!' });
const { code, data } = await channel.sendMessage(params);
if (code === 0) {
  console.log('Message sent:', data);
} else {
  console.log('Send failed. Code:', code);
}
```

### `channel.sendMessage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Appendix: Implement likes in an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use a custom message type to implement a like feature.

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

    NCEngine.registerCustomMessages([{
      messageType: 'Xapp:Chatroom:Like',
      isPersited: true,
      isCounted: true,
    }]);
```

### `messages.forEach`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Appendix: Implement likes in an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`
- Summary: Use a custom message type to implement a like feature.

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

    NCEngine.registerCustomMessages([{
      messageType: 'Xapp:Chatroom:Like',
      isPersited: true,
      isCounted: true,
    }]);
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 7: Get remote messages
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: Enable **Open Channel Cloud Storage** to store open channel messages on the server.

Example excerpt:

```ts
const query = OpenChannel.createOpenChannelMessagesQuery({
  channelId: 'my-open-channel',
  pageSize: 10,
  isAscending: false, // false: newest first, true: oldest first
  startTime: 0,       // Unix timestamp; 0 = start from the latest
});

const { code, data: page } = await query.loadNextPage();
if (code === 0) {
  console.log('Messages:', page.data);
} else {
  console.log('Failed to get messages. Code:', code);
}
```

### `query.loadNextPage`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quickstart.md`
- Document / heading: Quick start: Open channel / Step 8: Recall a message
- Browser UAT: `auto`
- Confidence: `medium`
- Summary: To remove a message for all participants, use `deleteMessageForAll` with the `Message` object:

Example excerpt:

```ts
const channel = new OpenChannel('my-open-channel');

// First retrieve the message object from history
const query = OpenChannel.createOpenChannelMessagesQuery({
  channelId: 'my-open-channel',
  pageSize: 10,
  isAscending: false,
  startTime: 0,
});
const { code, data: page } = await query.loadNextPage();
if (code === 0 && page.data.length > 0) {
  const { code: recallCode } = await channel.deleteMessageForAll(page.data[0]);
  if (recallCode === 0) {
    console.log('Message recalled');
  }
}
```

### `OpenChannel`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `open-channel/quit.md`
- Document / heading: Leave an open channel / Leave an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `extra` | `string` | No | Optional extra data to send when exiting the open channel. |

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `isOk` | `boolean` | Whether the exit request succeeded. |
| `code` | `number` | Status code. `0` means success. |

Example excerpt:

```ts
import { OpenChannel } from '@nexconn/chat';

const channel = new OpenChannel('<open-channel-id>');
const { code } = await channel.exitChannel('source=leave-button');
if (code === 0) {
  console.log('Left the open channel');
} else {
  console.log('Failed to leave. Code:', code);
}
```

### `channel.exitChannel`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `open-channel/quit.md`
- Document / heading: Leave an open channel / Leave an open channel
- Browser UAT: `requires-auth`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `extra` | `string` | No | Optional extra data to send when exiting the open channel. |

Return value:

| Field | Type | Description |
|:---|:---|:---|
| `isOk` | `boolean` | Whether the exit request succeeded. |
| `code` | `number` | Status code. `0` means success. |

Example excerpt:

```ts
import { OpenChannel } from '@nexconn/chat';

const channel = new OpenChannel('<open-channel-id>');
const { code } = await channel.exitChannel('source=leave-button');
if (code === 0) {
  console.log('Left the open channel');
} else {
  console.log('Failed to leave. Code:', code);
}
```

## user

### `FriendAddEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Listen for friendship events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive friendship-related events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  FriendAddEvent,
  FriendRemoveEvent,
  FriendApplicationStatusChangedEvent,
  FriendInfoChangedSyncEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('friend-handler', new UserHandler({
  onFriendAdd(event: FriendAddEvent): void {
    console.log('Friend added:', event);
  },
  onFriendRemove(event: FriendRemoveEvent): void {
    console.log('Friend removed:', event);
  },
  onFriendApplicationStatusChanged(event: FriendApplicationStatusChangedEvent): void {
    console.log('Friend application status changed:', event);
  },
  onFriendCleared({ operationTime }): void {
    console.log('Friend list cleared at:', operationTime);
  },
  onFriendInfoChangedSync(event: FriendInfoChangedSyncEvent): void {
    console.log('Friend info synced:', event);
  },
}));
```

### `FriendApplicationStatusChangedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Listen for friendship events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive friendship-related events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  FriendAddEvent,
  FriendRemoveEvent,
  FriendApplicationStatusChangedEvent,
  FriendInfoChangedSyncEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('friend-handler', new UserHandler({
  onFriendAdd(event: FriendAddEvent): void {
    console.log('Friend added:', event);
  },
  onFriendRemove(event: FriendRemoveEvent): void {
    console.log('Friend removed:', event);
  },
  onFriendApplicationStatusChanged(event: FriendApplicationStatusChangedEvent): void {
    console.log('Friend application status changed:', event);
  },
  onFriendCleared({ operationTime }): void {
    console.log('Friend list cleared at:', operationTime);
  },
  onFriendInfoChangedSync(event: FriendInfoChangedSyncEvent): void {
    console.log('Friend info synced:', event);
  },
}));
```

### `FriendInfoChangedSyncEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Listen for friendship events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive friendship-related events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  FriendAddEvent,
  FriendRemoveEvent,
  FriendApplicationStatusChangedEvent,
  FriendInfoChangedSyncEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('friend-handler', new UserHandler({
  onFriendAdd(event: FriendAddEvent): void {
    console.log('Friend added:', event);
  },
  onFriendRemove(event: FriendRemoveEvent): void {
    console.log('Friend removed:', event);
  },
  onFriendApplicationStatusChanged(event: FriendApplicationStatusChangedEvent): void {
    console.log('Friend application status changed:', event);
  },
  onFriendCleared({ operationTime }): void {
    console.log('Friend list cleared at:', operationTime);
  },
  onFriendInfoChangedSync(event: FriendInfoChangedSyncEvent): void {
    console.log('Friend info synced:', event);
  },
}));
```

### `FriendRemoveEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Listen for friendship events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive friendship-related events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  FriendAddEvent,
  FriendRemoveEvent,
  FriendApplicationStatusChangedEvent,
  FriendInfoChangedSyncEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('friend-handler', new UserHandler({
  onFriendAdd(event: FriendAddEvent): void {
    console.log('Friend added:', event);
  },
  onFriendRemove(event: FriendRemoveEvent): void {
    console.log('Friend removed:', event);
  },
  onFriendApplicationStatusChanged(event: FriendApplicationStatusChangedEvent): void {
    console.log('Friend application status changed:', event);
  },
  onFriendCleared({ operationTime }): void {
    console.log('Friend list cleared at:', operationTime);
  },
  onFriendInfoChangedSync(event: FriendInfoChangedSyncEvent): void {
    console.log('Friend info synced:', event);
  },
}));
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Send a friend request
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

const { code } = await NCEngine.userModule.addFriend({
  userId: '<target-user-id>',
  extra: 'Hi, let\'s connect!',
});
if (code === 0) {
  console.log('Friend request sent');
}
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Listen for friendship events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive friendship-related events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  FriendAddEvent,
  FriendRemoveEvent,
  FriendApplicationStatusChangedEvent,
  FriendInfoChangedSyncEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('friend-handler', new UserHandler({
  onFriendAdd(event: FriendAddEvent): void {
    console.log('Friend added:', event);
  },
  onFriendRemove(event: FriendRemoveEvent): void {
    console.log('Friend removed:', event);
  },
  onFriendApplicationStatusChanged(event: FriendApplicationStatusChangedEvent): void {
    console.log('Friend application status changed:', event);
  },
  onFriendCleared({ operationTime }): void {
    console.log('Friend list cleared at:', operationTime);
  },
  onFriendInfoChangedSync(event: FriendInfoChangedSyncEvent): void {
    console.log('Friend info synced:', event);
  },
}));
```

### `NCEngine.addUserHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Listen for friendship events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive friendship-related events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  FriendAddEvent,
  FriendRemoveEvent,
  FriendApplicationStatusChangedEvent,
  FriendInfoChangedSyncEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('friend-handler', new UserHandler({
  onFriendAdd(event: FriendAddEvent): void {
    console.log('Friend added:', event);
  },
  onFriendRemove(event: FriendRemoveEvent): void {
    console.log('Friend removed:', event);
  },
  onFriendApplicationStatusChanged(event: FriendApplicationStatusChangedEvent): void {
    console.log('Friend application status changed:', event);
  },
  onFriendCleared({ operationTime }): void {
    console.log('Friend list cleared at:', operationTime);
  },
  onFriendInfoChangedSync(event: FriendInfoChangedSyncEvent): void {
    console.log('Friend info synced:', event);
  },
}));
```

### `NCEngine.removeUserHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Listen for friendship events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive friendship-related events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  FriendAddEvent,
  FriendRemoveEvent,
  FriendApplicationStatusChangedEvent,
  FriendInfoChangedSyncEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('friend-handler', new UserHandler({
  onFriendAdd(event: FriendAddEvent): void {
    console.log('Friend added:', event);
  },
  onFriendRemove(event: FriendRemoveEvent): void {
    console.log('Friend removed:', event);
  },
  onFriendApplicationStatusChanged(event: FriendApplicationStatusChangedEvent): void {
    console.log('Friend application status changed:', event);
  },
  onFriendCleared({ operationTime }): void {
    console.log('Friend list cleared at:', operationTime);
  },
  onFriendInfoChangedSync(event: FriendInfoChangedSyncEvent): void {
    console.log('Friend info synced:', event);
  },
}));
```

### `NCEngine.userModule.acceptFriendApplication`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Accept a friend request
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.userModule.acceptFriendApplication('<requester-user-id>');
if (code === 0) {
  console.log('Friend request accepted');
}
```

### `NCEngine.userModule.addFriend`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Send a friend request
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

const { code } = await NCEngine.userModule.addFriend({
  userId: '<target-user-id>',
  extra: 'Hi, let\'s connect!',
});
if (code === 0) {
  console.log('Friend request sent');
}
```

### `NCEngine.userModule.getFriendsInfo`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Get the friend list
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code, data } = await NCEngine.userModule.getFriendsInfo(['<user-id-1>', '<user-id-2>']);
if (code === 0) {
  console.log('Friends:', data);
}
```

### `NCEngine.userModule.refuseFriendApplication`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Reject a friend request
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.userModule.refuseFriendApplication('<requester-user-id>');
if (code === 0) {
  console.log('Friend request rejected');
}
```

### `NCEngine.userModule.removeFriends`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Remove a friend
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.userModule.removeFriends(['<friend-user-id>']);
if (code === 0) {
  console.log('Friend removed');
}
```

### `UserHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Listen for friendship events
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive friendship-related events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  FriendAddEvent,
  FriendRemoveEvent,
  FriendApplicationStatusChangedEvent,
  FriendInfoChangedSyncEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('friend-handler', new UserHandler({
  onFriendAdd(event: FriendAddEvent): void {
    console.log('Friend added:', event);
  },
  onFriendRemove(event: FriendRemoveEvent): void {
    console.log('Friend removed:', event);
  },
  onFriendApplicationStatusChanged(event: FriendApplicationStatusChangedEvent): void {
    console.log('Friend application status changed:', event);
  },
  onFriendCleared({ operationTime }): void {
    console.log('Friend list cleared at:', operationTime);
  },
  onFriendInfoChangedSync(event: FriendInfoChangedSyncEvent): void {
    console.log('Friend info synced:', event);
  },
}));
```

### `userModule.acceptFriendApplication`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Accept a friend request
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.userModule.acceptFriendApplication('<requester-user-id>');
if (code === 0) {
  console.log('Friend request accepted');
}
```

### `userModule.addFriend`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Send a friend request
- Browser UAT: `requires-auth`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

const { code } = await NCEngine.userModule.addFriend({
  userId: '<target-user-id>',
  extra: 'Hi, let\'s connect!',
});
if (code === 0) {
  console.log('Friend request sent');
}
```

### `userModule.getFriendsInfo`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Get the friend list
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code, data } = await NCEngine.userModule.getFriendsInfo(['<user-id-1>', '<user-id-2>']);
if (code === 0) {
  console.log('Friends:', data);
}
```

### `userModule.refuseFriendApplication`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Reject a friend request
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.userModule.refuseFriendApplication('<requester-user-id>');
if (code === 0) {
  console.log('Friend request rejected');
}
```

### `userModule.removeFriends`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/friend-manager.md`
- Document / heading: Manage friends / Remove a friend
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.userModule.removeFriends(['<friend-user-id>']);
if (code === 0) {
  console.log('Friend removed');
}
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Subscribe to a user's online status
- Browser UAT: `manual`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `userIds` | `string[]` | Yes | Array of user IDs to subscribe to |
| `subscribeType` | `SubscribeType` | Yes | Subscription type. Use `SubscribeType.ONLINE_STATUS` for online status. |
| `expiry` | `number` | No | Subscription validity period in seconds. Omit for non-expiring subscriptions. |

Example excerpt:

```ts
import { NCEngine, SubscribeType } from '@nexconn/chat';

const { code } = await NCEngine.userModule.subscribeEvent({
  userIds: ['user1', 'user2', 'user3'],
  subscribeType: SubscribeType.ONLINE_STATUS,
});
if (code === 0) {
  console.log('Subscribed to online status');
}
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Listen for online status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive online status events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  SubscriptionChangedEvent,
  SubscriptionSyncCompletedEvent,
  SubscriptionChangedOnOtherDevicesEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('online-status-handler', new UserHandler({
  onSubscriptionChanged(event: SubscriptionChangedEvent): void {
    event.events.forEach((item) => {
      console.log('User status changed:', item);
    });
  },
  onSubscriptionSyncCompleted(event: SubscriptionSyncCompletedEvent): void {
    console.log('Subscription sync completed for type:', event.type);
  },
  onSubscriptionChangedOnOtherDevices(event: SubscriptionChangedOnOtherDevicesEvent): void {
    event.events.forEach((item) => {
      console.log('Subscription changed on another device:', item);
    });
  },
}));
```

### `NCEngine.addUserHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Listen for online status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive online status events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  SubscriptionChangedEvent,
  SubscriptionSyncCompletedEvent,
  SubscriptionChangedOnOtherDevicesEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('online-status-handler', new UserHandler({
  onSubscriptionChanged(event: SubscriptionChangedEvent): void {
    event.events.forEach((item) => {
      console.log('User status changed:', item);
    });
  },
  onSubscriptionSyncCompleted(event: SubscriptionSyncCompletedEvent): void {
    console.log('Subscription sync completed for type:', event.type);
  },
  onSubscriptionChangedOnOtherDevices(event: SubscriptionChangedOnOtherDevicesEvent): void {
    event.events.forEach((item) => {
      console.log('Subscription changed on another device:', item);
    });
  },
}));
```

### `NCEngine.removeUserHandler`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Listen for online status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive online status events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  SubscriptionChangedEvent,
  SubscriptionSyncCompletedEvent,
  SubscriptionChangedOnOtherDevicesEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('online-status-handler', new UserHandler({
  onSubscriptionChanged(event: SubscriptionChangedEvent): void {
    event.events.forEach((item) => {
      console.log('User status changed:', item);
    });
  },
  onSubscriptionSyncCompleted(event: SubscriptionSyncCompletedEvent): void {
    console.log('Subscription sync completed for type:', event.type);
  },
  onSubscriptionChangedOnOtherDevices(event: SubscriptionChangedOnOtherDevicesEvent): void {
    event.events.forEach((item) => {
      console.log('Subscription changed on another device:', item);
    });
  },
}));
```

### `NCEngine.userModule.subscribeEvent`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Subscribe to a user's online status
- Browser UAT: `manual`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `userIds` | `string[]` | Yes | Array of user IDs to subscribe to |
| `subscribeType` | `SubscribeType` | Yes | Subscription type. Use `SubscribeType.ONLINE_STATUS` for online status. |
| `expiry` | `number` | No | Subscription validity period in seconds. Omit for non-expiring subscriptions. |

Example excerpt:

```ts
import { NCEngine, SubscribeType } from '@nexconn/chat';

const { code } = await NCEngine.userModule.subscribeEvent({
  userIds: ['user1', 'user2', 'user3'],
  subscribeType: SubscribeType.ONLINE_STATUS,
});
if (code === 0) {
  console.log('Subscribed to online status');
}
```

### `NCEngine.userModule.unsubscribeEvent`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Unsubscribe
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.userModule.unsubscribeEvent({
  userIds: ['user1', 'user2'],
  subscribeType: SubscribeType.ONLINE_STATUS,
});
```

### `SubscribeType`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Subscribe to a user's online status
- Browser UAT: `manual`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `userIds` | `string[]` | Yes | Array of user IDs to subscribe to |
| `subscribeType` | `SubscribeType` | Yes | Subscription type. Use `SubscribeType.ONLINE_STATUS` for online status. |
| `expiry` | `number` | No | Subscription validity period in seconds. Omit for non-expiring subscriptions. |

Example excerpt:

```ts
import { NCEngine, SubscribeType } from '@nexconn/chat';

const { code } = await NCEngine.userModule.subscribeEvent({
  userIds: ['user1', 'user2', 'user3'],
  subscribeType: SubscribeType.ONLINE_STATUS,
});
if (code === 0) {
  console.log('Subscribed to online status');
}
```

### `SubscriptionChangedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Listen for online status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive online status events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  SubscriptionChangedEvent,
  SubscriptionSyncCompletedEvent,
  SubscriptionChangedOnOtherDevicesEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('online-status-handler', new UserHandler({
  onSubscriptionChanged(event: SubscriptionChangedEvent): void {
    event.events.forEach((item) => {
      console.log('User status changed:', item);
    });
  },
  onSubscriptionSyncCompleted(event: SubscriptionSyncCompletedEvent): void {
    console.log('Subscription sync completed for type:', event.type);
  },
  onSubscriptionChangedOnOtherDevices(event: SubscriptionChangedOnOtherDevicesEvent): void {
    event.events.forEach((item) => {
      console.log('Subscription changed on another device:', item);
    });
  },
}));
```

### `SubscriptionChangedOnOtherDevicesEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Listen for online status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive online status events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  SubscriptionChangedEvent,
  SubscriptionSyncCompletedEvent,
  SubscriptionChangedOnOtherDevicesEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('online-status-handler', new UserHandler({
  onSubscriptionChanged(event: SubscriptionChangedEvent): void {
    event.events.forEach((item) => {
      console.log('User status changed:', item);
    });
  },
  onSubscriptionSyncCompleted(event: SubscriptionSyncCompletedEvent): void {
    console.log('Subscription sync completed for type:', event.type);
  },
  onSubscriptionChangedOnOtherDevices(event: SubscriptionChangedOnOtherDevicesEvent): void {
    event.events.forEach((item) => {
      console.log('Subscription changed on another device:', item);
    });
  },
}));
```

### `SubscriptionSyncCompletedEvent`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Listen for online status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive online status events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  SubscriptionChangedEvent,
  SubscriptionSyncCompletedEvent,
  SubscriptionChangedOnOtherDevicesEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('online-status-handler', new UserHandler({
  onSubscriptionChanged(event: SubscriptionChangedEvent): void {
    event.events.forEach((item) => {
      console.log('User status changed:', item);
    });
  },
  onSubscriptionSyncCompleted(event: SubscriptionSyncCompletedEvent): void {
    console.log('Subscription sync completed for type:', event.type);
  },
  onSubscriptionChangedOnOtherDevices(event: SubscriptionChangedOnOtherDevicesEvent): void {
    event.events.forEach((item) => {
      console.log('Subscription changed on another device:', item);
    });
  },
}));
```

### `UserHandler`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Listen for online status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive online status events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  SubscriptionChangedEvent,
  SubscriptionSyncCompletedEvent,
  SubscriptionChangedOnOtherDevicesEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('online-status-handler', new UserHandler({
  onSubscriptionChanged(event: SubscriptionChangedEvent): void {
    event.events.forEach((item) => {
      console.log('User status changed:', item);
    });
  },
  onSubscriptionSyncCompleted(event: SubscriptionSyncCompletedEvent): void {
    console.log('Subscription sync completed for type:', event.type);
  },
  onSubscriptionChangedOnOtherDevices(event: SubscriptionChangedOnOtherDevicesEvent): void {
    event.events.forEach((item) => {
      console.log('Subscription changed on another device:', item);
    });
  },
}));
```

### `event.events.forEach`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Listen for online status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive online status events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  SubscriptionChangedEvent,
  SubscriptionSyncCompletedEvent,
  SubscriptionChangedOnOtherDevicesEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('online-status-handler', new UserHandler({
  onSubscriptionChanged(event: SubscriptionChangedEvent): void {
    event.events.forEach((item) => {
      console.log('User status changed:', item);
    });
  },
  onSubscriptionSyncCompleted(event: SubscriptionSyncCompletedEvent): void {
    console.log('Subscription sync completed for type:', event.type);
  },
  onSubscriptionChangedOnOtherDevices(event: SubscriptionChangedOnOtherDevicesEvent): void {
    event.events.forEach((item) => {
      console.log('Subscription changed on another device:', item);
    });
  },
}));
```

### `events.forEach`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Listen for online status changes
- Browser UAT: `manual`
- Confidence: `medium`
- Summary: Register a `UserHandler` to receive online status events:

Example excerpt:

```ts
import {
  NCEngine,
  UserHandler,
  SubscriptionChangedEvent,
  SubscriptionSyncCompletedEvent,
  SubscriptionChangedOnOtherDevicesEvent,
} from '@nexconn/chat';

NCEngine.addUserHandler('online-status-handler', new UserHandler({
  onSubscriptionChanged(event: SubscriptionChangedEvent): void {
    event.events.forEach((item) => {
      console.log('User status changed:', item);
    });
  },
  onSubscriptionSyncCompleted(event: SubscriptionSyncCompletedEvent): void {
    console.log('Subscription sync completed for type:', event.type);
  },
  onSubscriptionChangedOnOtherDevices(event: SubscriptionChangedOnOtherDevicesEvent): void {
    event.events.forEach((item) => {
      console.log('Subscription changed on another device:', item);
    });
  },
}));
```

### `userModule.subscribeEvent`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Subscribe to a user's online status
- Browser UAT: `manual`
- Confidence: `medium`

Parameters/options:

| Parameter | Type | Required | Description |
|:---|:---|:---|:---|
| `userIds` | `string[]` | Yes | Array of user IDs to subscribe to |
| `subscribeType` | `SubscribeType` | Yes | Subscription type. Use `SubscribeType.ONLINE_STATUS` for online status. |
| `expiry` | `number` | No | Subscription validity period in seconds. Omit for non-expiring subscriptions. |

Example excerpt:

```ts
import { NCEngine, SubscribeType } from '@nexconn/chat';

const { code } = await NCEngine.userModule.subscribeEvent({
  userIds: ['user1', 'user2', 'user3'],
  subscribeType: SubscribeType.ONLINE_STATUS,
});
if (code === 0) {
  console.log('Subscribed to online status');
}
```

### `userModule.unsubscribeEvent`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/subscribe_online.md`
- Document / heading: Subscribe to online status / Unsubscribe
- Browser UAT: `manual`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.userModule.unsubscribeEvent({
  userIds: ['user1', 'user2'],
  subscribeType: SubscribeType.ONLINE_STATUS,
});
```

### `NCEngine`

- Package: `@nexconn/chat`
- Kind: `class/type/enum`
- Source: `user/user_profiles.md`
- Document / heading: Manage user profiles / Get the current user's profile
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

const { code, data } = await NCEngine.userModule.getMyUserProfile();
if (code === 0) {
  console.log('User profile:', data);
}
```

### `NCEngine.userModule.getMyUserProfile`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/user_profiles.md`
- Document / heading: Manage user profiles / Get the current user's profile
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

const { code, data } = await NCEngine.userModule.getMyUserProfile();
if (code === 0) {
  console.log('User profile:', data);
}
```

### `NCEngine.userModule.getUserProfiles`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/user_profiles.md`
- Document / heading: Manage user profiles / Get another user's profile
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code, data } = await NCEngine.userModule.getUserProfiles(['<user-id>']);
if (code === 0) {
  console.log('User profile:', data?.[0]);
}
```

### `NCEngine.userModule.updateMyUserProfile`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/user_profiles.md`
- Document / heading: Manage user profiles / Update the current user's profile
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.userModule.updateMyUserProfile({
  name: 'John Doe',
  avatarUrl: 'https://example.com/avatar.png',
  extProfile: {
    bio: 'Hello, world!',
  },
});
if (code === 0) {
  console.log('Profile updated');
}
```

### `userModule.getMyUserProfile`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/user_profiles.md`
- Document / heading: Manage user profiles / Get the current user's profile
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
import { NCEngine } from '@nexconn/chat';

const { code, data } = await NCEngine.userModule.getMyUserProfile();
if (code === 0) {
  console.log('User profile:', data);
}
```

### `userModule.getUserProfiles`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/user_profiles.md`
- Document / heading: Manage user profiles / Get another user's profile
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code, data } = await NCEngine.userModule.getUserProfiles(['<user-id>']);
if (code === 0) {
  console.log('User profile:', data?.[0]);
}
```

### `userModule.updateMyUserProfile`

- Package: `@nexconn/chat`
- Kind: `method`
- Source: `user/user_profiles.md`
- Document / heading: Manage user profiles / Update the current user's profile
- Browser UAT: `unknown`
- Confidence: `medium`

Example excerpt:

```ts
const { code } = await NCEngine.userModule.updateMyUserProfile({
  name: 'John Doe',
  avatarUrl: 'https://example.com/avatar.png',
  extProfile: {
    bio: 'Hello, world!',
  },
});
if (code === 0) {
  console.log('Profile updated');
}
```

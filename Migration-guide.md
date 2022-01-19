Version 3 of the intercom Node SDK contains a number of breaking changes. It has been designed to work with Intercom API version 2.4 and above. See [Changelog](https://developers.intercom.com/building-apps/docs/api-changelog) and [API v2.4 documentation](https://developers.intercom.com/intercom-api-reference/reference) for more detail. 

This guide will help you update your integration so that it keeps working as expected after you upgrade to v3.

## Main changes

- Updated Node SDK to support Intercom APIs > v2.x
- Removed methods deprecated in API v2.x
- Removed support for callbacks and replaced it solely with promise-based approach
- Updated dependencies

## Breaking changes

### No more callbacks

We decided to get rid of callbacks, as [they're not a common approach in the modern state of Javascript](http://callbackhell.com/). All functions have been made asynchronous, which means that you can use them as Promises with `async/await` sugar syntax as well.

Old way:
```
client.contact.create(data, (data) => {something happens here});
```

New way:

```
const createdContact = await client.contact.create(data);
```

### Typescript

We have introduced Typescript to ease usage of the library by developers who want autocompletion with other features Typescript provides. The package is transpiled to Javascript with types definitions. So it should work for both Javascript and Typescript users.

### Removed classes

| Removed Class | Replacement Class | Notes |
| ------------- | ------------- | ---------- |
| `User`  | `Contact`  |  Users & leads (formerly contacts) have been consolidated into one high level `Contact` resource.      |
| `Customer`  | `Contact`  |  `Contact` replaces the `Customer` resource and inherits all the functionality of that class.  |

Note that these classes were removed as part of the major update to **API v2.x**.

### New and replaced methods
#### Admins

| Operation                | Old method | New/Replacement Method    |
| ------------------------ | ---------- | ------------------------- |
| List all activities logs | -          | `admin.listAllActivities` |
| Find Current Admin       | `admin.me` | -                         |

#### Companies

| Operation                          | Old method         | New/Replacement Method                                                                               |
| ---------------------------------- | ------------------ | ---------------------------------------------------------------------------------------------------- |
| Delete Company                     | -                  | `companies.delete({ id })`                                                                           |
| Attach Contact to Company          | -                  | `companies.attachContact({ companyId, contactId })`                                                  |
| Detach Contact from Company        | -                  | `companies.detachContact({ companyId, contactId })`                                                  |
| List attached Contacts for Company | -                  | `companies.listAttachedContacts({ companyId, page, perPage })`                                       |
| List attached Segments for Company | -                  | `companies.listAttachedSegments({ companyId })`                                                      |
| Manually scroll Companies          | -                  | `companies.scroll.next({scrollParam})`                                                               |
| Update Companies                   | `companies.create` | `companies.update({createdAt, name, monthlySpend, plan, size, website, industry, customAttributes})` |

#### Contacts

| Operation                            | Old method      | New/Replacement Method                                                                                                               |
| ------------------------------------ | --------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Archive Contact                      | -               | `contacts.archive({id})`                                                                                                             |
| Unarchive Contact                    | -               | `contacts.unarchive({id})`                                                                                                           |
| List attached Companies              | -               | `contacts.listAttachedCompanies({id})`                                                                                               |
| List attached Tags                   | -               | `contacts.listAttachedTags({id})`                                                                                                    |
| List attached Segments               | -               | `contacts.listAttachedSegments({id})`                                                                                                |
| List attached Email subscriptions    | -               | `contacts.listAttachedEmailSubscriptions({id})`                                                                                      |
| Search Contact by filters            | -               | `contacts.search({data})`                                                                                                            |
| Create Contact (User)                | -               | `contacts.createUser({externalId phone, name, avatar, signedUpAt, lastSeenAt, ownerId, isUnsubscribedFromEmails, customAttributes})` |
| Create Contact (Lead)                | `leads.create`  | `contacts.createLead({phone, name, avatar, signedUpAt, lastSeenAt, ownerId, isUnsubscribedFromEmails, customAttributes})`            |                                        |
| List Leads by                        | `leads.listBy`  | -                                                                                                                                    |
| Convert Lead                         | `leads.convert` | -                                                                                                                                    |

#### Conversations

| Operation                                     | Old method            | New/Replacement Method                                                                      |
| --------------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------- |
| Create Conversation                           | -                     | `conversation.create({userId, body})`                                                       |
| Update Conversation                           | -                     | `conversation.update({id, markRead, customAttributes})`                                     |
| Snooze Conversation                           | -                     | `conversation.snooze({id, adminId, snoozedUntil})`                                          |
| Close Conversation                            | -                     | `conversation.close({id, adminId, body})`                                                   |
| Open Conversation                             | -                     | `conversation.open({id, adminId})`                                                          |
| Attach Contact to Conversation as admin       | -                     | `conversation.attachContact({id, adminId, customer})`                                       |
| Attach Contact to Conversation as contact     | -                     | `conversation.attachContact({id, userId, intercomUserId, email, customer})`                 |
| Detach Contact from Conversation as admin     | -                     | `conversation.detachContact({conversationId, contactId, adminId})`                          |
| Search Conversation using nested/flat filters | -                     | `conversation.search({data})`                                                               |
| Redact Conversation part                      | -                     | `conversation.redactConversationPart({conversationId, conversationPartId, sourceId, type})` |
| Reply to Conversation by its ID as user       | `conversations.reply` | `conversation.replyByIdAsUser({id, body, intercomUserId, userId, email, attachmentUrls})`   |
| Reply to Conversation by its ID as admin      | `conversations.reply` | `conversation.replyByIdAsAdmin({id, adminId, body, messageType, attachmentUrls})`           |
| Reply to Conversation by last as user         | `conversations.reply` | `conversation.replyByLastAsUser({body, intercomUserId, userId, email, attachmentUrls})`     |
| Reply to Conversation by last as admin        | `conversations.reply` | `conversation.replyByLastAsAdmin({adminId, body, messageType, attachmentUrls})`             |

#### Data Attributes

| Operation             | Old method | New/Replacement Method                                                 |
| --------------------- | ---------- | ---------------------------------------------------------------------- |
| Create Data Attribute | -          | `dataAttribute.create({ name, model, dataType, description, options})` |
| Update Data Attribute | -          | `dataAttribute.update({id, archived, description, options})`           |
| List Data Attributes  | -          | `dataAttribute.list({includeArchived, model})`                         |

#### Events

| Operation      | Old method   | New/Replacement Method |
| -------------- | ------------ | ---------------------- |
| Events Bulk | `event.bulk` | -                      |

#### Tags

| Operation          | Old method  | New/Replacement Method                                   |
| ------------------ | ----------- | -------------------------------------------------------- |
| Tag Contact        | -           | `tags.tagContact({contactId, tagId})`                    |
| Untag Contact      | -           | `tags.untagContact({contactId, tagId})`                  |
| Tag Conversation   | -           | `tags.tagConversation({conversationId, tagId, adminId})` |
| Untag Conversation | -           | `tags.untagConversation({conversationId, tagId})`        |
| Tag Companies      | -           | `tags.tagCompanies({companiesIds, tagName})`             |
| Untag Companies    | -           | `tags.untagCompanies({companiesIds, tagName})`           |
| Create Tag         | tags.create | `tags.create({name})`                                    |
| Update Tag         | tags.create | `tags.update({id, name})`                                |

#### Teams

| Operation       | Old method | New/Replacement Method |
| --------------- | ---------- | ---------------------- |
| Find Team by ID | -          | `teams.find({id})`     |
| List Teams      | -          | `teams.list()`         |


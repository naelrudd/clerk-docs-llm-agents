# searchUsers()

> `searchUsers()` requires `@clerk/backend` 3.32.0 or later.

Retrieves one page of the users in your instance that match the given filters, or of all users when none are given. By default, the page is returned in descending order by creation date (newest first).

Pages are linked by the `cursor` in the response. Pass `cursor.startingAfter` as `startingAfter` to get the next page, until it is `null`, or `cursor.endingBefore` as `endingBefore` to get the previous page. Paging by cursor works with every `orderBy` and does not slow down on later pages.

Results are eventually consistent: a user created, updated, or deleted a short time ago may not yet be reflected in which users are returned, in their order, or in any count. To read a user right after you change them, get them by ID with `getUser()`.

Returns a `data` property that contains an array of [`User`](https://clerk.com/docs/reference/backend/types/backend-user.md) objects, and a `cursor` property with the position of the adjacent pages. There is no `totalCount`; pass `remainingCount` to get a count in the `cursor`.

```typescript
function searchUsers(params: UserSearchParams): Promise<UserSearchResponse>
```

## `UserSearchParams`

| Property              | Type                                                                                                                                                                                     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `banned?`             | `boolean`                                                                                                                                                                                | Filters users that are banned (`true`) or not banned (`false`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `createdAtAfter?`     | `number`                                                                                                                                                                                 | Filters users who were created after the given date (with millisecond precision).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `createdAtBefore?`    | `number`                                                                                                                                                                                 | Filters users who were created before the given date (with millisecond precision).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `deprovisioned?`      | `boolean`                                                                                                                                                                                | Filters users that are deprovisioned (`true`) or not deprovisioned (`false`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `emailAddress?`       | `string[]`                                                                                                                                                                    | Filters users with the specified email addresses. Accepts up to 100 email addresses.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `emailAddressQuery?`  | `string`                                                                                                                                                                                 | Filters users with emails that match the given query, via case-insensitive partial match. For example, `emailAddressQuery=ello` will match a user with the email `HELLO@example.com`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `endingBefore?`       | `string`                                                                                                                                                                                 | The `cursor.endingBefore` of a previous page. Returns the page before that one. It cannot be combined with `startingAfter`. A page read backward can hold fewer users than `limit` even when more users exist.                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `externalId?`         | `string[]`                                                                                                                                                                    | Filters users with the specified external IDs. Accepts up to 100 external IDs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `lastActiveAtAfter?`  | `number`                                                                                                                                                                                 | Filters users who were last active after the given date (with millisecond precision).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `lastActiveAtBefore?` | `number`                                                                                                                                                                                 | Filters users who were last active before the given date (with millisecond precision).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `lastSignInAtAfter?`  | `number`                                                                                                                                                                                 | Filters users who were last signed in after the given date (with millisecond precision).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `lastSignInAtBefore?` | `number`                                                                                                                                                                                 | Filters users who were last signed in before the given date (with millisecond precision).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `limit?`              | `number`                                                                                                                                                                                 | Maximum number of users returned per page. Must be an integer greater than zero and less than `501`. Defaults to `10`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `metadata?`           | <code><a href="https://clerk.com/docs/reference/backend/types/backend-user-search-metadata-filter.md">UserSearchMetadataFilter</a>[]</code>                                              | Filters users that match every one of the given metadata filters. Accepts up to 10 filters.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `nameQuery?`          | `string`                                                                                                                                                                                 | Filters users with names that match the given query, via case-insensitive partial match.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `orderBy?`            | `WithSign`<`"created_at" | "updated_at" | "email_address" | "web3wallet" | "first_name" | "last_name" | "phone_number" | "username" | "last_active_at" | "last_sign_in_at"`> | Filters users in a particular order. Prefix a value with `+` to sort in ascending order, or `-` to sort in descending order. Defaults to `-created_at`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `organizationId?`     | `string[]`                                                                                                                                                                    | Filters users who are members of the specified Organizations. Accepts up to 100 Organization IDs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `phoneNumber?`        | `string[]`                                                                                                                                                                    | Filters users with the specified phone numbers. Accepts up to 100 phone numbers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `phoneNumberQuery?`   | `string`                                                                                                                                                                                 | Filters users with phone numbers that match the given query, via case-insensitive partial match. For example, `phoneNumberQuery=555` will match a user with the phone number `+1555xxxxxxx`.                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `provider?`           | `string`                                                                                                                                                                                 | Filters users that have an external account with the specified provider, for example `oauth_google`. Must be used together with `providerUserId`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `providerUserId?`     | `string[]`                                                                                                                                                                    | Filters users with the specified provider user IDs for the given `provider`. Must be used together with `provider`. Accepts up to 100 provider user IDs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `query?`              | `string`                                                                                                                                                                                 | Filters users matching the given query across email addresses, phone numbers, usernames, Web3 wallet addresses, user IDs, first names, and last names. Partial matches supported.                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `remainingCount?`     | `100 | 1000 | 10000 | "exact"`                                                                                                                                                | Also counts the users from the start of this page onward, this page included. On the first page that is every user the request matches. A number counts up to that many: the response's cursor carries `remainingCountExact` when there are fewer users than the number, and otherwise `remainingCountAtLeast`, set to that number. `'exact'` counts them all, with no limit. It takes longer the more users match, and the request fails if the count does not finish in time. The count is computed separately from the page. Treat it as a close estimate: it can differ slightly from the number of users that paging through the results returns. |
| `startingAfter?`      | `string`                                                                                                                                                                                 | The `cursor.startingAfter` of the previous page. Omit it for the first page, and keep every other parameter the same across pages.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `userId?`             | `string[]`                                                                                                                                                                    | Filters users with the specified user IDs. Accepts up to 100 user IDs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `username?`           | `string[]`                                                                                                                                                                    | Filters users with the specified usernames. Accepts up to 100 usernames.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `usernameQuery?`      | `string`                                                                                                                                                                                 | Filters users with usernames that match the given query, via case-insensitive partial match. For example, `usernameQuery=CoolUser` will match a user with the username `SomeCoolUser`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `web3Wallet?`         | `string[]`                                                                                                                                                                    | Filters users with the specified Web3 wallet addresses. Accepts up to 100 Web3 wallet addresses.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

## Usage

> Using `clerkClient` varies based on the SDK you're using. Refer to the [overview](https://clerk.com/docs/reference/backend/overview.md) for usage details, including guidance on [how to access the `userId` and other properties](https://clerk.com/docs/reference/backend/overview.md#example-get-the-userid-and-other-properties).

### Basic

```tsx
const { data, cursor } = await clerkClient.users.searchUsers()
```

### Page through users

Cursor pagination works with every `orderBy` value and filter. Request the first page without a cursor. For later pages, pass either `cursor.startingAfter` as `startingAfter` or `cursor.endingBefore` as `endingBefore`, not both. `cursor.hasNextPage` tells you whether more users follow the current page.

The following example gets the users who signed in most recently, then the next page, then the page before it:

```tsx
const firstPage = await clerkClient.users.searchUsers({
  limit: 100,
  orderBy: '-last_sign_in_at',
})

if (firstPage.cursor.startingAfter) {
  const nextPage = await clerkClient.users.searchUsers({
    limit: 100,
    orderBy: '-last_sign_in_at',
    startingAfter: firstPage.cursor.startingAfter,
  })

  if (nextPage.cursor.endingBefore) {
    const previousPage = await clerkClient.users.searchUsers({
      limit: 100,
      orderBy: '-last_sign_in_at',
      endingBefore: nextPage.cursor.endingBefore,
    })
  }
}
```

When you page through users:

- Keep `limit`, `orderBy`, and every filter the same across requests. A cursor belongs to the order it was issued for, and the request fails if you pass it with a different `orderBy`.
- A page you read backward with `endingBefore` can hold fewer users than `limit`, even when more users exist before it.

### Retrieve every user

To export, sync, or read all of your users, page forward until `cursor.startingAfter` is `null`. Set `limit` to an integer from 1 to 500.

The following example gets users one at a time without holding the entire list in memory:

```tsx
async function* listAllUsers() {
  let startingAfter: string | undefined

  while (true) {
    const { data, cursor } = await clerkClient.users.searchUsers({
      limit: 500,
      orderBy: '+created_at',
      startingAfter,
    })
    yield* data

    if (!cursor.startingAfter) return
    startingAfter = cursor.startingAfter
  }
}

for await (const user of listAllUsers()) {
  // Replace this with your export or sync logic.
  console.log(user.id)
}
```

The export can miss users who sign up or change while it runs.

### Count the remaining users

Pass `remainingCount` to count the users from the start of the current page onward, including the page itself. On the first page, that's every user the request matches. Set it to `100`, `1000`, or `10000` to count up to that many, or to `'exact'` to count them all.

If you pass a number, the `cursor` has `remainingCountExact` when fewer users than that number remain. Otherwise, it has `remainingCountAtLeast`, set to that number. If you pass `'exact'`, the `cursor` has `remainingCountExact`.

The following example shows the number of users who match, up to 1,000:

```tsx
const { data, cursor } = await clerkClient.users.searchUsers({
  limit: 20,
  remainingCount: 1000,
})

if (cursor.remainingCountExact !== undefined) {
  console.log(`${cursor.remainingCountExact} users match.`)
} else {
  console.log(`At least ${cursor.remainingCountAtLeast} users match.`)
}
```

Clerk computes the count separately from the page, so it can differ slightly from the number of users you get by paging through the results.

A larger number makes the request slower, and an exact count takes longer the more users match. If an exact count doesn't finish in time, the request fails with a `422` error and the code `users_exact_count_timed_out`. Retry with a number, or without `remainingCount`.

### Filter by metadata

Use `metadata` to get the users whose [public, private, or unsafe metadata](https://clerk.com/docs/guides/users/extending.md) matches the filters you pass. Pass up to 10 filters. A user must match all of them. See the [`UserSearchMetadataFilter` object](https://clerk.com/docs/reference/backend/types/backend-user-search-metadata-filter.md) for the filter properties.

If a key holds an array, `equals` matches any item in it. A negated `equals` filter matches only users who have the key with a different value. Pass boolean and numeric values as strings, such as `'true'` and `'5'`.

The following example gets the users on the `pro` plan who have a Stripe customer ID in their private metadata and don't have an `onboardingComplete` key in their public metadata:

```tsx
const { data, cursor } = await clerkClient.users.searchUsers({
  limit: 50,
  metadata: [
    { scope: 'public', key: 'plan', match: 'equals', value: 'pro' },
    { scope: 'private', key: 'stripeCustomerId', match: 'exists' },
    { scope: 'public', key: 'onboardingComplete', match: 'exists', negate: true },
  ],
})
```

To get the next page, pass the same `metadata` with `startingAfter`, as described in [Page through users](#page-through-users).

## Backend API (BAPI) endpoint

This method in the SDK is a wrapper around the BAPI endpoint `GET/users` with `pagination=cursor`. See the [BAPI reference](https://clerk.com/docs/reference/backend-api/tag/users/GET/users) for more information.

---

## Sitemap

[Overview of all docs pages](https://clerk.com/docs/llms.txt)

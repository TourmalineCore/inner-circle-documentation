## Task
Fix hardcoded name-splitting logic in SidebarInfoBox [#47](https://github.com/orgs/TourmalineCore/projects/5/views/1?filterQuery=name&pane=issue&itemId=243725483&issue=TourmalineCore%7Cinner-circle-layout-ui%7C47#:~:text=logic%20in%20SidebarInfoBox-,%2347,-Open)

**I as a** developer
**Want to** fix how [SidebarInfoBox](https://github.com/TourmalineCore/inner-circle-layout-ui/blob/master/src/template/components/Sidebar/components/SidebarInfoBox/SidebarInfoBox.tsx) builds the "Surname F." name in the sidebar
**So that** it works for all names, not only the ones covered by hardcoded exceptions

**Description**

- `SidebarInfoBox` gets one merged `name` string and tries to split it into surname + first initial
- This does not work for some names, so there are hardcoded exceptions (`ank`, `snl`, `yu`) with a `TODO` comment
- New names with the same problem will break
- Investigate the better option to fix it: 
  - for example: pass `firstName` and `lastName` as separate fields instead of one merged string, and build "Surname F." from them directly
- Remove the `capitalize` function and all hardcoded exceptions

**Definition of Done**

1. No more string-splitting or hardcoded exceptions in `SidebarInfoBox`
2. Sidebar shows the correct name for all employees, including the old exception cases
3. Tests pass in pipeline

## Research report

### Why we can't parse the email
The email is the first name prefix and the last name joined together without a separator, and the prefix length is different for everyone (`n`, `yu`, `ank`...). From the string we can't tell where the first name ends and the last name starts, and this is why the exceptions appear. So we need to take the first name and last name as separate fields from the data.

### Option 1: request to employees-api (employees/get-profile)
The first name and last name are in the employees service, and we could make a request to get them, but this option doesn't work. UI should only call its own API, and the API calls other services. Layout doesn't have its own API, so layout can't call employees-api directly.

### Option 2: add `firstName` and `lastName` to the JWT
This is the only realistic option. `FirstName` and `LastName` are already stored in accounts-api, but the auth service currently takes only permissions and tenantId from there. The auth service needs to also put the first name and last name into the token. Then layout will just read them from the token and build "Lastname F." without any string parsing.

### Security
- The JWT content is not encrypted, anyone can read it with base64 decoding. But the token is given to the user, and the user will see only their own name in it. This is not a data leak.
- It's not possible to change the name in the token: the token is signed, and after any change the signature will not match.
- The name can be used only for display. We must not use it to decide access: we have id, permissions and tenantId for that.
- The name is personal data, but the token already has `corporateEmail`. This is data of the same level, and the first name and last name can almost be restored from it. No new type of personal data is added.

We need to discuss the options with the team before moving on to the implementation.

## Question

Where do we use `email` in our apis and uis? We are about to re-write from scratch our `auth-api` and `accounts-api` and make them a re-usable component for several SaaS products and personal data leakage is a serious concern. Thus, we will need to get rid of the email from the token because it can contain personal data, it is the case for us and for many other organizations.

What would it take for us to create `layout-api`? Will we be able to keep `layout-ui` with no auth in that case? `layout-api` in the first version might not have db and just proxy the name request to `employees-api`.

There is one more option that I see currently: we pass a callback to <Layout /> via props that can be used to load the name and it uses the currently opened ui endpoint that proxies the request to `employees-api`. The problem here is that we need to support that in each service via copy&paste.

To finally decide on this issue we need to complete the re-writing plan of `auth-api` and `accounts-api`. This issue will become a part of it.

Meanwhile, please check the first question regarding the usage of `email` from token across our services. It is needed for the planning of the re-write.

## Answer

I checked how our APIs and UIs use the email from the token (master branches).

Now auth-api puts the email into the token two times: as `corporateEmail` and as `nameIdentifier`. No service reads `nameIdentifier`.

### API

| Service | Uses email from token | Where | Why | What can be used instead |
|---|---|---|---|---|
| auth-api | no | - | creates the token and puts the email into it (`corporateEmail`, `nameIdentifier`), does not read anything from the token itself | - |
| accounts-api | yes | `AccountsController`: get all, get by id, edit, block, unblock | user can't do these actions with their own account, `canChangeAccountState` flag | need to find a solution |
| employees-api | yes | `get-profile`, `update-profile` | to find the current employee | `employeeId` (already in the token) |
| books-api | yes | 6 endpoints in `BooksController` | to get the current employee from employees-api by email | `employeeId` and `tenantId` (already in the token) |
| compensations-api | yes | `create`, `all` | to get the current employee from employees-api by email | `employeeId` and `tenantId` (already in the token) |
| documents-api | no | - | has the `GetCorporateEmail` method, but nothing calls it | - |
| invoices-api | no | - | takes `tenantId` and `employeeId` from the token | - |
| time-api | no | - | takes `tenantId` and `employeeId` from the token | - |
| items-api | no | - | takes `tenantId` from the token | - |
| email-sender | no | - | does not check the token | - |

### UI

| Service | Uses email from token | Where | Why | What can be used instead |
|---|---|---|---|---|
| layout-ui | yes | `Template.tsx`, `SidebarInfoBox` | name in the sidebar | name from another place (options in this issue) |
| accounts-ui | yes | its own copy of `Template.tsx` from layout | name in the sidebar | name from another place (options in this issue) |
| books-ui | no | - | uses only `permissions` and `employeeId` | - |
| invoices-ui | no | - | uses only `permissions` | - |
| time-ui | no | - | uses only `permissions` | - |
| inner-circle-ui | no | - | uses only `permissions` | - |
| compensations-ui | no | - | does not read the token | - |
| documents-ui | no | - | does not read the token | - |
| auth-ui | no | - | does not read the token | - |

## Question

Can you please expand the explanations regarding the accounts-api case? I didn't get it. The rest is clear and makes perfect sense.

## Answer

accounts-api takes the email from the token to find out which account belongs to the user who sends the request.

It needs this for two things:
1. A user can't edit, block or unblock their own account. accounts-api compares the account email with the email from the token. If they are the same, it returns an error.
2. accounts-api returns the `canChangeAccountState` flag for every account. For the user's own account it is `false`, so accounts-ui hides the action buttons for it.

We can't just use `employeeId` instead of the email: the account doesn't know the id of its employee, and the account id is not in the token. Now the account and the employee are connected only by email.

## Question

Please check and draw a mermaid chart to show how auth users, accounts, and employees depend on each other. It might be something to fix after we see how it is right now. My assumption is that there is a design mistake in who holds which IDs and that is what forced us to send emails in some places because `employeeId` wasn't enough there but our DBs links were broken either.

We need to fix the knowledge of entities between the services and dependency. As a result this case should be handled naturally.

What can be subject to change:
- Add or remove some ID columns to/from auth, accounts, and employees tables.
- Add or remove some IDs to/from the token.
- Calls that services make to each other at creation of user, account, and employee to create a new "user" in IC (please draw these calls flow chart too).

Please check the README.md of the repose, they contain the schema of the DB where these links are easy to spot.

## Answer

## How it works now

### Links between tables

```mermaid
erDiagram
    auth-api_AspNetUsers {
        bigint Id PK
        varchar UserName "email"
        bigint AccountId "id from accounts-api"
    }
    accounts-api_Accounts {
        bigint Id PK
        text CorporateEmail
    }
    inner-circle-employees-api_Employees {
        bigint Id PK
        text CorporateEmail
    }

    accounts-api_Accounts ||..|| auth-api_AspNetUsers : "by AccountId"
    accounts-api_Accounts ||..|| inner-circle-employees-api_Employees : "only by email"
    auth-api_AspNetUsers ||..|| inner-circle-employees-api_Employees : "only by email"
```

The tables are in different databases, so there are no foreign keys between them. `AccountId` in auth-api is the account id that accounts-api sends during registration, but for the database it is just a number: it does not check that this account exists. The links are kept only by the code.

### Creating a new user and logging in

The sequence diagrams here and below are simplified. To make it easier to see, three scenarios are put into one diagram: an administrator creates an account in accounts-ui, later the new user sets a password with the link from the email, and after that auth-ui logs in right away.

```mermaid
sequenceDiagram
    actor Admin as Manager
    participant AccUI as accounts-ui
    participant Acc as accounts-api
    participant Auth as auth-api
    participant Mail as email-sender
    participant Emp as inner-circle-employees-api
    participant AuthUI as auth-ui
    actor NewUser as New user

    Admin->>AccUI: fills in the account creation form
    AccUI->>Acc: POST create (email, name, roles, tenantId)
    Acc->>Acc: saves Account, gets accountId
    Acc->>Auth: POST register (AccountId, CorporateEmail)
    Auth->>Auth: saves User (UserName = email, AccountId)
    Auth->>Mail: POST send-welcome-link (To = email)
    Mail->>NewUser: email with a link to set a password
    Mail-->>Auth: 200
    Auth-->>Acc: 201
    Acc->>Emp: POST internal/create-employee (CorporateEmail, name, TenantId)
    Emp->>Emp: saves Employee, gets employeeId
    Emp-->>Acc: 201, id is not returned
    Acc-->>AccUI: 200 (accountId)
    AccUI-->>Admin: account is created
    NewUser->>AuthUI: opens the link from the email, enters a password
    AuthUI->>Auth: PUT change-password (email, token from the link, password)
    Auth->>Auth: finds User by email, sets the password
    Auth-->>AuthUI: 200
    AuthUI->>AuthUI: logs in right after the password is set
    AuthUI->>Auth: POST login (email, password)
    Auth->>Auth: finds User by email, checks the password and that User is not blocked
    Auth->>Acc: GET internal/account-permissions/{AccountId}
    Acc-->>Auth: 200 (permissions)
    Auth->>Acc: GET internal/get-tenantId-by-accountId/{AccountId}
    Acc-->>Auth: 200 (tenantId)
    Auth->>Emp: GET internal/get-employee?corporateEmail={email}
    Emp-->>Auth: 200 (employee)
    Auth-->>AuthUI: 200: accessToken (nameIdentifier, corporateEmail, employeeId, tenantId, permissions) and refreshToken
    AuthUI-->>NewUser: logged in
```

### Summary

The assumption is confirmed. Because the employee is linked to the other tables only by email, email is used everywhere we need to get to the employee. Besides login, which is shown in the diagram:
- accounts-api deletes the employee and changes their name by email;
- accounts-api finds the current user by the email from the token;
- inner-circle-employees-api finds the current employee (`get-profile`, `update-profile`) by the email from the token, even though `employeeId` is already in the token.

## How it can be fixed

The token already has `employeeId`, and it is added to `Accounts` when the employee is created. Then accounts-api finds the current account by `employeeId` from the token, and inner-circle-employees-api does not know anything about the account.

### Changes

- **Tables:** `EmployeeId` in `Accounts` is unique and can be empty until the employee is created. For existing accounts, fill it in once by email.
  How to fill it in for existing accounts:
  1. Add a temporary endpoint to accounts-api. For each account without `EmployeeId`, it gets the employee from inner-circle-employees-api by email and saves the employee id.
  2. Merge to master, so it goes to prod.
  3. Call the endpoint once on prod with Postman.
  4. Remove the endpoint and merge to master again.
- **Token:** without `corporateEmail` and `nameIdentifier`.
- **Calls by id instead of email:**
  - accounts-api deletes and changes the employee by `EmployeeId`, and deletes the auth user by `AccountId`;
  - accounts-api finds the current user by `employeeId` from the token;
  - inner-circle-employees-api finds the current employee by `employeeId` from the token;
  - books-api and compensations-api take `employeeId` and `tenantId` from the token, so the call to inner-circle-employees-api by email is not needed anymore.
  
layout-ui and account-management-ui will not be able to show the name from the email in the sidebar, so this display needs to be removed or changed

### Links after the changes

```mermaid
erDiagram
    auth-api_AspNetUsers {
        bigint Id PK
        varchar UserName "email"
        bigint AccountId "id from accounts-api"
    }
    accounts-api_Accounts {
        bigint Id PK
        text CorporateEmail
        bigint EmployeeId "new: id from inner-circle-employees-api, can be empty"
    }
    inner-circle-employees-api_Employees {
        bigint Id PK
        text CorporateEmail
    }

    accounts-api_Accounts ||..|| auth-api_AspNetUsers : "by AccountId"
    accounts-api_Accounts ||..|| inner-circle-employees-api_Employees : "by EmployeeId"
```

### Creating and logging in after the changes

```mermaid
sequenceDiagram
    actor Admin as Manager
    participant AccUI as accounts-ui
    participant Acc as accounts-api
    participant Auth as auth-api
    participant Mail as email-sender
    participant Emp as inner-circle-employees-api
    participant AuthUI as auth-ui
    actor NewUser as New user

    Admin->>AccUI: fills in the account creation form
    AccUI->>Acc: POST create (email, name, roles, tenantId)
    Acc->>Acc: saves Account, gets accountId
    Acc->>Auth: POST register (AccountId, CorporateEmail)
    Auth->>Auth: saves User (UserName = email, AccountId)
    Auth->>Mail: POST send-welcome-link (To = email)
    Mail->>NewUser: email with a link to set a password
    Mail-->>Auth: 200
    Auth-->>Acc: 201
    Acc->>Emp: POST internal/create-employee (CorporateEmail, name, TenantId)
    Emp->>Emp: saves Employee, gets employeeId
    Emp-->>Acc: 201 (employeeId)
    Acc->>Acc: saves EmployeeId in Account
    Acc-->>AccUI: 200 (accountId)
    AccUI-->>Admin: account is created
    NewUser->>AuthUI: opens the link from the email, enters a password
    AuthUI->>Auth: PUT change-password (email, token from the link, password)
    Auth->>Auth: finds User by email, sets the password
    Auth-->>AuthUI: 200
    AuthUI->>AuthUI: logs in right after the password is set
    AuthUI->>Auth: POST login (email, password)
    Auth->>Auth: finds User by email, checks the password and that User is not blocked
    Auth->>Acc: GET internal/account-permissions/{AccountId}
    Acc-->>Auth: 200 (permissions)
    Auth->>Acc: GET internal/get-tenantId-by-accountId/{AccountId}
    Acc-->>Auth: 200 (tenantId)
    Auth->>Acc: GET internal/get-employeeId-by-accountId/{AccountId} (new)
    Acc-->>Auth: 200 (employeeId)
    Auth-->>AuthUI: 200: accessToken (employeeId, tenantId, permissions) and refreshToken
    AuthUI-->>NewUser: logged in
```

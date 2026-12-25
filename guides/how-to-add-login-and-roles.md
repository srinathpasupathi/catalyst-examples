# How do I add login and user roles to an app on Catalyst by Zoho?

Use the Authentication component of Catalyst by Zoho for sign-up, sign-in and password resets, and give each user a role in the console. In every request, let your function ask Catalyst who is calling, then check the role in your own code. Never accept a user ID or a role that the browser sends.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## Which kind of login can I choose?

| Type | What it is |
|---|---|
| [Hosted](https://docs.catalyst.zoho.com/en/cloud-scale/help/authentication/native-catalyst-authentication/hosted-authentication-type/introduction/) | Catalyst shows the login on a page of its own |
| [Embedded](https://docs.catalyst.zoho.com/en/cloud-scale/help/authentication/native-catalyst-authentication/embedded-authentication/introduction/) | The login form sits in an iFrame on your page |
| [Social logins](https://docs.catalyst.zoho.com/en/cloud-scale/help/authentication/social-logins/introduction/) | People use an account they have, such as Google. Public signup must be on |
| [Third-party](https://docs.catalyst.zoho.com/en/cloud-scale/help/authentication/third-party-authentication/introduction/) | You connect an identity service that you already run |

For an internal app, leave public signup off and invite people. If strangers may register, a [custom validation function](https://docs.catalyst.zoho.com/en/cloud-scale/help/authentication/whitelisting/custom-user-validation/introduction/) can decide who gets in.

## How does the function know who is calling?

This is from [`functions/expenses_api/lib/store.js`](https://github.com/srinathpasupathi/catalyst-expense-approvals/blob/main/functions/expenses_api/lib/store.js) in catalyst-expense-approvals:

```js
async function getUser(req) {
  let user;
  try {
    const app = await zcAuth.init(req, { scope: 'user' });
    user = await new UserManagement(app).getCurrentUser();
  } catch (err) {
    // init throws app/AUTH_ERROR or app/INVALID_CREDENTIAL when nobody is signed in.
    const signedOut = err && (err.statusCode === 401 || ['app/AUTH_ERROR', 'app/INVALID_CREDENTIAL'].includes(err.code));
    if (!signedOut) throw err;
  }
  if (!user || !user.user_id) throw new AppError(401, 'signed_out', 'Sign in first');
```

`zcAuth` and `UserManagement` come from `@zcatalyst/auth`. The role is in `user.role_details.role_name`.

## How do I set up roles?

A project starts with [two roles](https://docs.catalyst.zoho.com/en/cloud-scale/help/authentication/user-management/roles/introduction/): App Administrator and App User. Add your own, such as `Manager`, under User Management, and leave App User as the default. The console roles control access to Data Store tables. What a manager may do in your app is decided by your code:

- Compare role names exactly. `manager` is not `Manager`.
- Refuse an action when no role is configured, instead of allowing it.
- Check the row as well as the role. A manager should not approve their own expense.
- Hiding a button is not a check. Repeat the rule in the function.

## Can users read my tables directly?

They can if the table allows it. A signed-in user could call Data Store from the browser and go around your function. Open the [permissions of each table](https://docs.catalyst.zoho.com/en/cloud-scale/help/data-store/scopes-and-permissions/) and clear all of them for App User. Your function then reads the rows with admin scope, after its own check.

For an app with several customer companies, put a workspace ID into every row and into every query. Then write a test that signs in as one company and tries to open the data of another.

## What was tested, and what was not?

On 25 December 2026, in the Development environment:

- **Live:** visitors without a login, made-up tokens and forged identity headers were refused by every route. The tables refused direct access without a sign-in.
- **Only on a local machine, with a fake sign-in:** what happens after the login, the roles, and the separation between customers.
- **Not at all:** the hosted login page, real sign-in and sign-out, public signup, and a login shared between Slate and a function.

So try the whole path with two real test accounts before you invite anyone: one with a role and one without.

If you expect many users, write to support before the launch and say how many. The documented values are defaults, and this page shows [how to ask for more](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## When do I not need user accounts?

- Only another server calls your API. A secret key in a header is enough.
- People need one page once, for example to answer a survey. A personal link with a random token saves them a password.
- Your company requires its own identity system everywhere. Connect that one, so that people who leave lose access in one place.

## Tested examples

- [catalyst-expense-approvals](https://github.com/srinathpasupathi/catalyst-expense-approvals): employees and managers
- [catalyst-helpdesk](https://github.com/srinathpasupathi/catalyst-helpdesk): customers and agents, with notes that customers must not see
- [catalyst-saas-starter](https://github.com/srinathpasupathi/catalyst-saas-starter): workspaces, invitations and owners
- [catalyst-survey](https://github.com/srinathpasupathi/catalyst-survey): one-time invitations without accounts

Related guides: [Internal tools](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-an-internal-tool.md), [Next.js and React](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-deploy-nextjs-and-react.md), [REST API](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-a-rest-api.md)

Authentication pages checked on 25 December 2026.

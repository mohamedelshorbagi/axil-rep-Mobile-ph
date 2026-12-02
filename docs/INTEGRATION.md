# Integration — axil-rep-Mobile-ph

## How this repo connects to the others
Talks only to axil-rep-BE over REST. Pharmacy accounts are created by tele sales approval in the web app, and the password is set via an SMS link. Special discount decisions and order status changes arrive through BE notifications (push, SMS).

Related repositories: axil-rep-BE (REST API).

## Rules
- Contracts are owned by the producing repo (DB owns schema, BE owns the API). A consumer task starts only after the producing task is merged to `dev`.
- Cross-repo work is split into one Plane task per repo (each with its own branch and PR). Never edit another repository as part of an ordinary task.
- Breaking a contract requires coordinated tasks in every affected repo before merge; note the order in the task descriptions.
- Per-company deployment: connection addresses, credentials and branding come from environment/configuration, never from source.

## Typical task dependency direction
DB schema task, then BE service task, then FE / Mobile / Mobile-ph screens.

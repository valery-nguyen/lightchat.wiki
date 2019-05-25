# Frontend Routes
Our components are organized as follows:

* `Root`
  - `App`
    - `Header`
    - (main component goes here)
    - `Footer`

The following routes, defined in App, will render components nested under the main component:

* `/`
  - `Splash`
* `/login`
  - `SessionForm`
* `/signup`
  - `SessionForm`
* `/`
  - `UserChannels`
  - `DirectMessages`
  - `MainChat`
* `/channels`
  - `Channels`
* `/users/:userId`
  - `Profile`
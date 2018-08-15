# **Frontend Routes**

Component hierarchy:
- `Root`
  - `App`
    - (main component goes here)

Routes defined in `App`:
- `/`
  - When not logged in:
    - `NavBar`
    - `Splash`
    - `Footer`
  - When logged in:
    - `Header`
    - `ServerIndex`
      - `ServerIndexItem`
    - `UserInfo`
- `/login`
  - `SessionForm`
- `/signup`
  - `SessionForm`
- `/channels/:serverId/:channelId`
  - `Header`
  - `ChannelIndex`
    - `ChannelIndexItem`
  - `MessageIndex`
    - `MessageIndexItem`
  - `MessageForm`
  - `MembershipIndex`
    - `MembershipIndexItem`
- `/home/:serverId/:channelId`
  - `Header`
  - `Search`
  - `MessageIndex`
    - `MessageIndexItem`
  - `MembershipIndex`
    - `MembershipIndexItem`
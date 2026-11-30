# Agent HQ releases

Installers and updates for Agent HQ. Download the latest version from
[Releases](https://github.com/mohamedelsagaei-dev/agent-hq-releases/releases/latest).

- **Windows:** `AgentHQ-Setup-<version>.exe`
- **macOS:** `AgentHQ-<version>-macOS.dmg`

## Installing

- **Windows:** run `AgentHQ-Setup-<version>.exe`. If Windows shows "Windows protected your PC", choose
  **More info**, then **Run anyway**.
- **macOS:** open the `.dmg` and drag Agent HQ to Applications. The app is not signed by Apple yet, so macOS refuses
  to open it the first time. Run this once in Terminal, then open it:

  ```
  xattr -cr "/Applications/Agent HQ.app"
  ```

Once installed, Agent HQ updates itself: Settings > Updates.

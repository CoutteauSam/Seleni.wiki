### Preface

This page is more intendent for me personally so that I don't forget any steps

### Checklist

- add Features
- merge everything to `development` using pull requests
- test all features again
  - client
  - LAN
  - server (https://www.curseforge.com/minecraft/mc-mods/auth-me)
- **change version in `gradle.properties`**
- merge `development` into `main`
- run `.\gradlew build` on code from `main`
- make new release on github
- check if jitpack still works
- publish on curseforge
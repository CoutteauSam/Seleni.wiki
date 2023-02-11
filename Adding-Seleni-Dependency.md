In order to add Seleni as a dependency to your (modding) project, you will need to add the following additions to your project files.
You might need to reimport/rebuild/reload your (gradle) project after these changes.

---
**build.gradle**

`repositories {`
```gradle
	maven { url = "https://jitpack.io/" }
```
`}`

...

`dependencies {`
```gradle
	modImplementation("net.fabricmc.fabric-api:fabric-api:${fabric_version}")
	modImplementation("com.github.apace100:origins-fabric:${origins_version}")
	modImplementation("com.github.virtuoel:pehkui:${pehkui_version}")
	modImplementation("com.github.CoutteauSam:Seleni:${seleni_version}")
```
`}`

---
**gradle.properties**
```gradle
fabric_version=0.73.2+1.19.3
origins_version=1.8.1
pehkui_version=3.6.3
seleni_version=0.2.1
```
_(Change these versions to the ones relevant to your project)_

---

## Extras

### Badge

<img src="https://raw.githubusercontent.com/CoutteauSam/Seleni/main/extra/seleni_badge.png" width="200">

```
https://raw.githubusercontent.com/CoutteauSam/Seleni/main/extra/seleni_badge.png
```

### Links

**Wiki:** 
```
https://github.com/CoutteauSam/Seleni/wiki
```
**Github:**
```
https://github.com/CoutteauSam/Seleni
```
**CurseForge:**
```
https://www.curseforge.com/minecraft/mc-mods/seleni
```
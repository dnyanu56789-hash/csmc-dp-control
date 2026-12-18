# CSMC DP App — Remote Control Guide

App control karnyasathi ya repo madhli **`status.json`** file ughad → **Pencil icon (Edit)** dab → khalilpaiki hava to code copy-paste kar → **Commit changes** dab.

*(Badal lagu hoyla 1 te 5 minute lagtat. Test kartana phone madhun app purna band karun punha ughad.)*

---

### 1. App CHALU thevnyasathi (Normal ON)
```json
{
  "active": true,
  "message": "Seva tatpurti band aahe. Krupaya nantar prayatna kara.",
  "minVersion": 1,
  "updateMessage": "Navin version aala aahe. Krupaya navin APK download kara.",
  "updateUrl": ""
}
```

---

### 2. App BAND karnyasathi (Lock / OFF)
*(Tula hava to message `"message"` madhye badlu shaktos)*
```json
{
  "active": false,
  "message": "Seva tatpurti band aahe. Krupaya nantar prayatna kara.",
  "minVersion": 1,
  "updateMessage": "Navin version aala aahe. Krupaya navin APK download kara.",
  "updateUrl": ""
}
```

---

### 3. Navin Update denyasathi (Force Update)
*(Navin APK banavtana `app.js` madhye `CURRENT_APP_VERSION = 2` kar, mag ithe `"minVersion": 2` ani `"updateUrl"` madhye navin APK chi download link tak)*
```json
{
  "active": true,
  "message": "Seva tatpurti band aahe. Krupaya nantar prayatna kara.",
  "minVersion": 2,
  "updateMessage": "App cha navin version aala aahe. Krupaya update download kara.",
  "updateUrl": "[https://ithe-navin-apk-chi-link-tak.com](https://ithe-navin-apk-chi-link-tak.com)"
}
```

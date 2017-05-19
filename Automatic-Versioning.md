# Automated Versioning

First goto `Edit Scheme` -> `Build` -> `Pre-Actions` and add a `New Run Script Action`. And then paste this script:

```bash
buildNumber=$(/usr/libexec/PlistBuddy -c "Print CFBundleVersion" "${PROJECT_DIR}/${INFOPLIST_FILE}")
buildNumber=$(($buildNumber + 1))
/usr/libexec/PlistBuddy -c "Set :CFBundleVersion $buildNumber" "${PROJECT_DIR}/${INFOPLIST_FILE}"
```

Now every time you click the "play" button the Build Number will be incremented before the build actually started. So your Apps build Number and your Xcode's build Number will be in sync.
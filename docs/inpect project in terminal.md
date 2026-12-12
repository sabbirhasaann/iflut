#### 1. List all iOS files
```bash
find ios -maxdepth 4 -type f | sort
```

#### 2. Inspect AppDelegate
```bash
cat ios/Runner/AppDelegate.swift
```

#### 3. Inspect Info.plist
```bash
cat ios/Runner/Info.plist
```

#### 4. Inspect Podfile
```bash
cat ios/Podfile
```

#### 5. Inspect Xcode build configurations
```bash
grep -nE \
'PRODUCT_BUNDLE_IDENTIFIER|IPHONEOS_DEPLOYMENT_TARGET|SWIFT_VERSION|CODE_SIGN' \
ios/Runner.xcodeproj/project.pbxproj
```

#### 6. Inspect Flutter release configuration
```bash
cat ios/Flutter/Release.xcconfig```

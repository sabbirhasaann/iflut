- 1. Verify Bundle Identifier
grep "PRODUCT_BUNDLE_IDENTIFIER" \
ios/Runner.xcodeproj/project.pbxproj

- 2. Verify Display Name
grep -A1 "CFBundleDisplayName" \
ios/Runner/Info.plist

- 3. Verify version
grep "^version:" pubspec.yaml
### Bundling the app to be run on iOS devices
1. Open `Edit Scheme` settings on Xcode
2. Change `Build Configuration` for `Run` to `Release`
3. Build the app

#### Manual bundling
If for some reason running on `Release` doesn't automatically generate the `main.jsbundle` file, do the following:
1. `react-native bundle --minify --entry-file index.js --platform ios --dev false --bundle-output ./ios/release/main.jsbundle --assets-dest ./ios/release`
2. Select Xcode project target -> `Copy Bundle Resources` -> `Add Other...`
3. Add the generated `main.jsbundle` file and `release` folder from step 1
3. Build the app

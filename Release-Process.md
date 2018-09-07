1. Update develop branch with fixes, enhancements, etc.
2. Update version number in `WorldWind.js` and check in.
3. Execute `npm run build` to generate build artifacts and check in.
4. Execute `npm version x.y.z` to update `package.json` and tag the version.
5. Push the `develop` branch and the new `tags\vx.y.z` branch.
6. Upload the `worldwind.js`, worldwind.min.js` and `images.zip` files from build to the new release. 
7. Execute `npm publish` to publish to the npm repository
8. Merge `develop` into `master` 
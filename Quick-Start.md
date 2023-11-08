## MANUAL INSTALL ON NEW MAC

Here are quick start instructions for getting the app running on a new mac.

_Note that the default `gsgo` and `art-assets` branches may not be working, so you might need to find out what the 'latest working set' is from someone. For example, at the time of this writing `dev-next` is tuned for a specific art-assets branch called `fall_2023_cross-site`_
```
git clone git@github.com:theRAPTLab/gsgo.git  
cd gsgo
git checkout dev-next

echo '{"GS_ASSETS_PROJECT_ROOT":"art-assets"}' > gs_packages/gem-srv/config/local-settings.json

mkdir gs_assets
cd gs_assets
git clone git@github.com:theRAPTLab/art-assets.git
cd ..
```
Next you'll manually check the environment
```
node -v; arch; echo $0; git branch --show-current; nvm which
```
Then you'll force the environment to be correct:
```
arch -x86_64 $0
nvm use
```
Then you'll try running the build and hopefully everything just works
```
npm ci
npm run bootstrap
npm run gem
```
Open up a browser window to `http://localhost`

--

See [#795](https://github.com/theRAPTLab/gsgo/pull/795) for source instructions
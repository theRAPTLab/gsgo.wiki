* `npm run bootstrap` -- runs lerna bootstrap, which is a distinct operation from building the libraries. It's essentially part of package management.  It essentially deletes ALL the node_modules directories, reinitializes each project in gs_packages, then figures out which ones are common and can be moved to the top-level so there aren't duplicates, and rewrites links as necessary (or it used to, npm may have changed). Bootstrap is only needed when adding any package through npm install  . You should always run bootstrap afterwards.

* `npm start` -- runs `build` and multiview `gem`

* `npm run mcp` -- runs the asset server, without all the gemsrv stuff.  This is used to test the asset server stand-alone

* `npm run build` -- builds everything, including URSYS so it generates the target libraries client.js and server.js that what is actually loaded when doing the `import UR from '@gemstep/ursys/client'`


Special Development Scripts

* `npm run ursys` -- a live compiler for the URSYS library for when Sri is modifying it when also modifying GEM server. Just for developing ursys using live reload
* `npm run sridev` -- special script just for Sri's development process
* `*:multi` -- creates multiple column views


Deprecated Scripts

* `npm run admin` -- old admin panel mockup
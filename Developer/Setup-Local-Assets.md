Projects and sprites are not stored in the main `gsgo` repo.  

They are stored separately in [art-assets](https://gitlab.com/stepsys/gem-step/art-assets).

These instructions explain how to use the art-assets assets in GEMSTEP.

1. Create a local asset server:
   1. Create a `gs_assets` folder at the root level of your `gsgo` repo -- you should have a folder at `gsgo/gs_assets`.  (Skip this if you've already created it).
   1. If you don't have it already, clone a local `art-assets` repo: https://gitlab.com/stepsys/gem-step/art-assets somewhere else on your hard disk.
   1. In the `art-assets` repo, switch to the `asset-server` branch: `git fetch&&git checkout asset-server`
   1. Copy the `art-assets` folder to `gsgo/gs_assets`. So you should end up with `gsgo/gs_assets/art-assets` folder. Inside that should be a `sprites` folder with about 80 items (`.json` and `.png` files).
   1. Rename `art-assets` to `local` (the default project root is `local`). You should end up with `gsgo/gs_assets/local` and `gsgo/gs_assets/local/projects` and `gsgo/gs_assets/local/sprites` folders.  (If you already have a 'local' folder, you can just copy the art-assets files over to the existing local folder).  e.g.:
    ```
    gsgo/gs_assets/local/
    gsgo/gs_assets/local/projects
    gsgo/gs_assets/local/sprites
    ```
1. Run `npm ci`
1. Run `npm run bootstrap`
1. Run `npm start`
1. Go to `http://localhost/app/main?project=decomposition` -- The project should load with all art assets.
1. On a separate computer, load a Viewer or CharController and make sure you can see the art assets.

---

See also !159
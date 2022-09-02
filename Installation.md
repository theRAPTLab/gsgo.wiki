[This  is a work in progress as of 3/2022]


# Overview
GEM-STEP consists of a suite of tools.  Running GEM-STEP requires setting up each of these systems.

I. Server
1. Set up the [development environment](Deployment/Installation)
2. Set up the repo
3. Set up local environment
	1. Read the [Settings Overview](Developer/Settings-Overview)
	2. [Set up Local Settings](Developer/Setup-Local-Settings)
	3. [Set up Local Assets](/Developer/Setup-Local-Assets)
4. Set up project assets
        * Sprites
        * Projects
5. (Optional: Set up Pozyx Tracking)
6. (Optional: Set up PTrack Tracking)
7. Set up locale -- tracking boundaries for specific pozyx/ptrack installation locations

8. [Daily Startup](https://gitlab.com/stepsys/gem-step/gsgo/-/blob/dev/docs/20-tooling/20-dev-running.md)
  ```
  npm run bootstrap  # only for first run or package rebuild
  npm run build      # only for server-side rebuild
  npm run gem        # daily startup
  ```

II. Curriculum Development
1. Set up project templates

II. Client Machines
1. Laptop / Chromebook / Tablet
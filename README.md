# Map tiles for leagueplans

The images behind the map on [leagueplans](https://www.leagueplans.com). The [Publish](.github/workflows/publish.yml) workflow deploys this repository's `docs/` folder to GitHub Pages, which serves it at `https://map.leagueplans.com/`. The map has a subdomain of its own because the files here come from an automated render of third-party data. Browsers keep each site's stored data to that site, and the app keeps its users' plans in the browser, so a file served from the app's own domain could read or change those plans. Served from a subdomain of its own, it can't.

The images are rendered from the Old School RuneScape game cache, as archived by [OpenRS2](https://archive.openrs2.org), by the [renderer](https://github.com/leagueplans/leagueplans.github.io/tree/master/maprender) in the leagueplans repository. The renderer reads the cache with RuneLite's [cache library](https://github.com/runelite/runelite/tree/master/cache).

## What's published

The game's world is a grid of game tiles on four planes, numbered 0 for the ground floor up to 3. A region is a square of 64 × 64 game tiles, which the community has taken to calling chunks. The images are published in two sets:

- **The world**: every region on every plane, each where it sits in the game's own coordinates.
- **The game maps**: the maps that the game's own world map lets players choose between, such as the surface, a dungeon or a city. The game builds each one from pieces of the world, laid out in coordinates of the map's own, so a game map can show areas side by side that are far apart in the world.

### Tiles

Both sets are cut into 256 × 256 px tiles in Leaflet's tile scheme, for a coordinate system in which one unit is one game tile. A tile's path is `<plane>/<zoom>/<x>_<y>.png`. At zoom 2, each tile shows one region at 4 px per game tile: its `x` is the region's x, and its `y` is −1 minus the region's y, because tile rows count down from the north while the game's y counts up. Each zoom below 2 halves the scale, down to zoom −3. A tile is only published if something is drawn on it. Tiles that would be fully transparent, such as those beyond the edges of the world, are left out.

A tile's path depends only on its coordinates, so a new render replaces images in place. The world's tiles never move. A game map's tiles move only if the game rearranges that map.

### Files

- `docs/<plane>/<zoom>/<x>_<y>.png`: the world's tiles.
- `docs/index.json`: every world tile that's published. Most of the grid has nothing drawn on it, so without the index the app would request many tiles that don't exist, each a wasted round trip that also shows as an error in the browser's console.
- `docs/places.json`: the place names on the game's world map, each with its position and kind.
- `docs/maps.json`: the game maps, each with its name, the pieces of the world it shows and where it shows them, and the entrances that the game links between maps.
- `docs/maps/<id>/`: the tiles of the game map with that id in `maps.json`, in that map's coordinates, with an `index.json` of their own.
- `docs/unmapped/`: the parts of the world that no game map shows, such as instances, in the game's own coordinates, with an `index.json` of their own.

## Updates

The [Update the map](.github/workflows/update-map.yml) workflow runs every Thursday at 06:00 UTC, which is typically after the game's weekly update, and can be run by hand. It renders the newest cache of the live game in the OpenRS2 archive, with the renderer on the leagueplans repository's `master` branch, and compares the result with `docs/`. If anything changed, it opens a pull request that adds, replaces or deletes only the tiles whose pixels changed, and updates the JSON files. A run that changes nothing opens no pull request.

Check the render before merging. A version of the cache library that can't fully read a cache can produce a partial set of tiles, and the render's report, in the pull request's description, warns when a render has more than 5% fewer world tiles than are published. The [renderer's README](https://github.com/leagueplans/leagueplans.github.io/blob/master/maprender/README.md#the-cache-library) has advice for this scenario.

Merging the pull request publishes the render: the Publish workflow deploys `docs/` whenever it changes on `main`, and can be run by hand to deploy it again. Responses are cached for up to four hours, so changed tiles can take that long to appear.

## Security

The render runs third-party code on a file from a third party's archive, so the job that runs it can't write to the repository. A second job, which can, checks that the render holds only tiles, `index.json`, `places.json`, `maps.json`, `.nojekyll` and `CNAME`, and under `maps/` and `unmapped/` only tiles and `index.json`, before it opens the pull request. Nothing else can be published under the map's domain this way. Files added to `docs/` by hand aren't checked.

## Attribution

Created using intellectual property belonging to Jagex Limited under the terms of Jagex's [Fan Content Policy](https://legal.jagex.com/docs/policies/fan-content-policy). This content is not endorsed by or affiliated with Jagex.

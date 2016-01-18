## `AdLayersAPI`
* `refresh(string adUnit)`: Refresh a single ad unit.
* `refreshAll()`: Refresh all ad units.
* `lazyLoadAd(object args)`: Lazy-load an ad. See individual ad servers for object properties.
* `debug()`: Enable debug mode.

## `AdLayersDFPAPI`
* `lazyLoadAd(object args)`
   * String `slotName` _Required._ The unique name for this ad slot. This is appended to `adLayersDFP.adUnitPrefix` to form the ad div's ID.
   * String `format` _Optional._ The ad unit to model in building this ad slot. This is what you configured in the WordPress Admin (and most likely, chose to not render on load).

      If this is provided, `path`, `sizes`, `targeting`, and `sizeMapping` can all be derived from the ad slot data. However, if any of those is provided, it overrides the information pulled from the ad slot data. If this is absent, you must provide `path` and `sizes`, at a minimum.
   * String `path` _Optional_. The ad slot path, e.g. `/6355419/Travel/Europe/France/Paris`.
   * Array `sizes` _Optional_. The ad slot size(s), e.g. `[300,250]` or `[[300,250],[300x600]]`.
   * Object `targeting` _Optional_. `key`: `value` targeting pairs passed to `setTargeting()`, e.g. `{"test": ["infinitescroll"]}`
   * Array `sizeMapping` _Optional_. Size mapping to pass to `defineSizeMapping()`.

## Merge with Nexo

Just Add **plugins/BetterModel/build.zip** to Pack.import.from_location in Nexo/settings.yml.

```yaml
  import:
    default_assets: true
    external_packs: true
    from_location:
    - plugins/BetterModel/build.zip
    from_url: []
    external_pack_order: []
    model_engine: #Disable all of that if you're using BetterModel's general model.
      import_pack: false
      exclude_shaders: false
```

## Parent docs
- [Merge with external resources](https://github.com/toxicity188/BetterModel/wiki/Merge-with-external-resources)
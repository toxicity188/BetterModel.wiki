Since there's some frequently asked question about merging, I want to notice about how to merge with external resource.

### ItemsAdder
Note that you need ItemsAdder at least equals or more than version [4.0.4](https://github.com/PluginBugs/Issues-ItemsAdder/issues/3969).  
```yaml
build-folder-location: ItemsAdder/contents/BetterModel/resourcepack
pack-type: folder #BetterModel/config.yml
```

### Nexo
```yaml
build-folder-location: Nexo/pack/external_packs/BetterModel
pack-type: zip #BetterModel/config.yml
```
You can set BetterModel's destination directory to **Nexo/pack/external_packs/BetterModel**.  
Also the pack type 'zip' is more faster than folder.

```yaml
  import:
    default_assets: true
    external_packs: true
    from_location: []
    from_url: []
    external_pack_order: []
    model_engine: #Set all of this to false
      import_pack: false
      exclude_shaders: false
```
You need to disable ModelEngine merge in Nexo's config.


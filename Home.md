いろいろとやってみたが、Callback Hell を避けるため EventBus を使うことにした。

## EventBus
https://github.com/greenrobot/EventBus
```
compile 'org.greenrobot:eventbus:3.0.0'
```

## Support for @Subscribe in kotlin #286
https://github.com/greenrobot/EventBus/issues/286

```
apply plugin: "kotlin-kapt"
```


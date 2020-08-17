### assets

`assets`最初是在`compilation`上创建出来的。

在`compiler.emitAssets`调用的时候输出文件。

assets在被创建出来后会不断的更新，最终会在`compiler.run`的最后阶段触发 `compiler.emitAssets`方法输出最终编译完成的文件。




### assets的生成和更新

生成`assets`，分为 `createModuleAssets` `createChunkAssets`  

在`seal`阶段分别会调用上述两个方法

```js
// lib/compilation.js
seal() {
    //...
    this.createModuleAssets();
    if (this.hooks.shouldGenerateChunkAssets.call() !== false) {
        this.hooks.beforeChunkAssets.call();
        this.createChunkAssets();
    }
    //...
}
```

创建**moduleAssets**，初次调用的时候，由于没有buildInfo.assets,所以未执行`this.emitAsset`

***那么modules.buildInfo.assets是在何时更新的？***

```js
// lib/compilation.js
createModuleAssets() {
    for (let i = 0; i < this.modules.length; i++) {
        const module = this.modules[i];
        // 初次进来的时候modules.buildInfo.assets还未生成
        if (module.buildInfo.assets) {
            const assetsInfo = module.buildInfo.assetsInfo;
            for (const assetName of Object.keys(module.buildInfo.assets)) {
                const fileName = this.getPath(assetName);
                this.emitAsset(
                    fileName,
                    module.buildInfo.assets[assetName],
                    assetsInfo ? assetsInfo.get(assetName) : undefined
                );
                this.hooks.moduleAsset.call(module, fileName);
            }
        }
    }
}
```

创建**chunkAssets**

```js
// lib/compilation.js
createChunkAssets() 
    const outputOptions = this.outputOptions;
    const cachedSourceMap = new Map();
    /** @type {Map<string, {hash: string, source: Source, chunk: Chunk}>} */
    const alreadyWrittenFiles = new Map();
    for (let i = 0; i < this.chunks.length; i++) {
        const chunk = this.chunks[i];
        chunk.files = [];
        let source;
        let file;
        let filenameTemplate;
        try {
            const template = chunk.hasRuntime()
                ? this.mainTemplate
                : this.chunkTemplate;
            const manifest = template.getRenderManifest({
                chunk,
                hash: this.hash,
                fullHash: this.fullHash,
                outputOptions,
                moduleTemplates: this.moduleTemplates,
                dependencyTemplates: this.dependencyTemplates
            }); // [{ render(), filenameTemplate, pathOptions, identifier, hash }]
            
            //  fileManifest: {
            //      filenameTemplate(),
            //		hash: '',
            //		identifier: '',
            //		pathOption: {hash, contentHashType, chunk},
            //		render(), 
        	//  }
            for (const fileManifest of manifest) {
                const cacheName = fileManifest.identifier;
                const usedHash = fileManifest.hash;
                filenameTemplate = fileManifest.filenameTemplate;
                //  这个函数会根据 filenameTemplate，pathOptions.hash 返回带hash的path
                const pathAndInfo = this.getPathWithInfo(
                    filenameTemplate,
                    fileManifest.pathOptions
                );
                file = pathAndInfo.path;
                const assetInfo = pathAndInfo.info;

                // check if the same filename was already written by another chunk
                const alreadyWritten = alreadyWrittenFiles.get(file);
                if (alreadyWritten !== undefined) {
                    if (alreadyWritten.hash === usedHash) {
                        if (this.cache) {
                            this.cache[cacheName] = {
                                hash: usedHash,
                                source: alreadyWritten.source
                            };
                        }
                        chunk.files.push(file);
                        this.hooks.chunkAsset.call(chunk, file);
                        continue;
                    } else {
                        throw new Error(
                            `Conflict: Multiple chunks emit assets to the same filename ${file}` +
                            ` (chunks ${alreadyWritten.chunk.id} and ${chunk.id})`
                        );
                    }
                }
                if (
                    this.cache &&
                    this.cache[cacheName] &&
                    this.cache[cacheName].hash === usedHash
                ) {
                    source = this.cache[cacheName].source;
                } else {
                    // 这里面的source 包含了 require('绝对路径')
                    source = fileManifest.render();
                    // Ensure that source is a cached source to avoid additional cost because of repeated access
                    if (!(source instanceof CachedSource)) {
                        const cacheEntry = cachedSourceMap.get(source);
                        if (cacheEntry) {
                            source = cacheEntry;
                        } else {
                            const cachedSource = new CachedSource(source);
                            cachedSourceMap.set(source, cachedSource);
                            source = cachedSource;
                        }
                    }
                    if (this.cache) {
                        this.cache[cacheName] = {
                            hash: usedHash,
                            source
                        };
                    }
                }
                // 不断的输出asset，挂载在 compilation.assets compilation.assetsInfo上
                // 根据替换后的file，输出assets
                this.emitAsset(file, source, assetInfo);
                chunk.files.push(file);
                this.hooks.chunkAsset.call(chunk, file);
                alreadyWrittenFiles.set(file, {
                    hash: usedHash,
                    source,
                    chunk
                });
            }
        } catch (err) {
            this.errors.push(
                new ChunkRenderError(chunk, file || filenameTemplate, err)
            );
        }
    }
}
```

上面的`pathAndInfo`来自于下面的两个函数调用

```js
// lib/compilation.js
getPathWithInfo(filename, data) {
    data = data || {};
    data.hash = data.hash || this.hash;
    return this.mainTemplate.getAssetPathWithInfo(filename, data);
}

// lib/MainTemplate.js
getAssetPathWithInfo(path, options) {
    const assetInfo = {};
    // TODO webpack 5: refactor assetPath hook to receive { path, info } object
    // 这里会根据文件模板字符串进行hash替换
    // paht: './js/[name]-[chunkhash:8].js'
    // option: {chunk: {Chunk}, hash, contentHashType: "javascript"}
    const newPath = this.hooks.assetPath.call(path, options, assetInfo);
    return { path: newPath, info: assetInfo };
}
```

### assets的输出

最后一步通过`emitAsset`添加 assets 信息

```js
// lib/compilation.js
emitAsset(file, source, assetInfo = {}) {
    if (this.assets[file]) {
        if (!isSourceEqual(this.assets[file], source)) {
            // TODO webpack 5: make this an error instead
            this.warnings.push(
                new WebpackError(`Conflict: Multiple assets emit different content to the same filename ${file}`)
            );
            this.assets[file] = source;
            this.assetsInfo.set(file, assetInfo);
            return;
        }
        const oldInfo = this.assetsInfo.get(file);
        this.assetsInfo.set(file, Object.assign({}, oldInfo, assetInfo));
        return;
    }
    this.assets[file] = source;
    this.assetsInfo.set(file, assetInfo);
}
```

### unseal() 

compilation 的 unseal 会清空 assets 信息



### 什么时候更改hash可以达到我们想要的效果？

```js
seal() {
    //...
    this.hooks.beforeModuleAssets.call();
    this.createModuleAssets();
    if (this.hooks.shouldGenerateChunkAssets.call() !== false) {
        this.hooks.beforeChunkAssets.call();
        this.createChunkAssets();
    }
    //...
}
```

上面可以看到有两个钩子可以供我们使用 `this.hooks.beforeModuleAssets`, `this.hooks.beforeChunkAssets` 我们在最后生成 `assets` 之前更改hash信息，这样生成的文件的hash就是我们想要的hash类型了。

### compiler 选择哪一个 hook ？

- `hooks.compilation.tap` 编译尚未完成，无法拿到编译后的 `sourceCode` 
- `hooks.afterCompile.tap` 这个 钩子函数在 `compilation.seal` 执行后，这时候 `moduleAssets ` `chunkAssets` 
- `hooks.emit.tapAsync` 文件准备输出的时候，这时候assets已经确定，准备按文件内容输出文件了；
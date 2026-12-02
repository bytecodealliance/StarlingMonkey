# Changelog

## [0.5.3](https://github.com/bytecodealliance/StarlingMonkey/compare/starlingmonkey-v0.5.2...starlingmonkey-v0.5.3) (2026-12-02)


### Bug Fixes

* **blob:** harden Blob.text() against null bodies and overflow ([#374](https://github.com/bytecodealliance/StarlingMonkey/issues/374)) ([53b04a1](https://github.com/bytecodealliance/StarlingMonkey/commit/53b04a125e4190a2445cfe531af3c4a202d44f97))

## [0.5.2](https://github.com/bytecodealliance/StarlingMonkey/compare/starlingmonkey-v0.5.1...starlingmonkey-v0.5.2) (2026-11-23)


### Bug Fixes

* Bump URL crate version ([#371](https://github.com/bytecodealliance/StarlingMonkey/issues/371)) ([057cec6](https://github.com/bytecodealliance/StarlingMonkey/commit/057cec668b2c864cccc0ced91ba860ce7ebca562))

## [0.5.1](https://github.com/bytecodealliance/StarlingMonkey/compare/starlingmonkey-v0.5.0...starlingmonkey-v0.5.1) (2026-11-13)


### Bug Fixes

* Internalize CryptoKey metadata on creation ([#367](https://github.com/bytecodealliance/StarlingMonkey/issues/367)) ([3a94a50](https://github.com/bytecodealliance/StarlingMonkey/commit/3a94a5012536b9e7c184ee4fe8b3b630bcd9dfc3))
* Throw on createDigestAlgorithm returning null in RSA verification ([#364](https://github.com/bytecodealliance/StarlingMonkey/issues/364)) ([9aba354](https://github.com/bytecodealliance/StarlingMonkey/commit/9aba354ec34fa6ed800e03fb431a5982105ace63))
* Update normalization and copy order in crypto algorithms ([#366](https://github.com/bytecodealliance/StarlingMonkey/issues/366)) ([82eafe4](https://github.com/bytecodealliance/StarlingMonkey/commit/82eafe4e514da62651c1ccf639d25b65e15ef837))

## [0.5.0](https://github.com/bytecodealliance/StarlingMonkey/compare/starlingmonkey-v0.4.0...starlingmonkey-v0.5.0) (2026-11-09)


### Features

* **crypto:** Add AES-CBC importKey and SubtleCrypto encrypt/decrypt ([#360](https://github.com/bytecodealliance/StarlingMonkey/issues/360)) ([0ab1f96](https://github.com/bytecodealliance/StarlingMonkey/commit/0ab1f96a61ef527bf9dfd57c617dfe483fb0fb11))
* **crypto:** Add PBKDF2 importKey and SubtleCrypto.deriveBits ([#346](https://github.com/bytecodealliance/StarlingMonkey/issues/346)) ([167a5b6](https://github.com/bytecodealliance/StarlingMonkey/commit/167a5b699f764ff7576bda18d3e20633d0facc46))


### Bug Fixes

* Distinguish between empty and no `key_ops` field ([#363](https://github.com/bytecodealliance/StarlingMonkey/issues/363)) ([d9ea7a3](https://github.com/bytecodealliance/StarlingMonkey/commit/d9ea7a319b0534cc31f8dae6f7f7d3916bc467ff))
* Distinguish between empty and no key_ops field ([d9ea7a3](https://github.com/bytecodealliance/StarlingMonkey/commit/d9ea7a319b0534cc31f8dae6f7f7d3916bc467ff))
* make CryptoKey class finalizable ([#362](https://github.com/bytecodealliance/StarlingMonkey/issues/362)) ([989d356](https://github.com/bytecodealliance/StarlingMonkey/commit/989d3563ca020ceda26043d40bfa9322f9e4c35e))
* Replace malformed UTF-8 and strip BOM in Response and Request `text()` and `json()` ([#348](https://github.com/bytecodealliance/StarlingMonkey/issues/348)) ([54b3329](https://github.com/bytecodealliance/StarlingMonkey/commit/54b3329b3ce818fd1f244e871e9c259b63667cda))
* **tests:** probe WPT endpoint for readiness before dispatching tests ([#361](https://github.com/bytecodealliance/StarlingMonkey/issues/361)) ([24fabdc](https://github.com/bytecodealliance/StarlingMonkey/commit/24fabdc9a279b002a68b7e07151eafc16826341b))
* **tests:** probe WPT endpoint for readiness instead of relying on stdout marker ([24fabdc](https://github.com/bytecodealliance/StarlingMonkey/commit/24fabdc9a279b002a68b7e07151eafc16826341b))

## [0.4.0](https://github.com/bytecodealliance/StarlingMonkey/compare/starlingmonkey-v0.3.0...starlingmonkey-v0.4.0) (2026-10-26)


### Features

* Allow resetting of engine at runtime ([#337](https://github.com/bytecodealliance/StarlingMonkey/issues/337)) ([e0d58d0](https://github.com/bytecodealliance/StarlingMonkey/commit/e0d58d0c82f49d22fbe82e35fb6222d24d552d8a))
* **crypto:** Add support for Ed25519 ([#330](https://github.com/bytecodealliance/StarlingMonkey/issues/330)) ([0539a47](https://github.com/bytecodealliance/StarlingMonkey/commit/0539a47c961eebd4d623a17250d40b2546f47e3e))
* implement Response.clone() ([#312](https://github.com/bytecodealliance/StarlingMonkey/issues/312)) ([5c671dd](https://github.com/bytecodealliance/StarlingMonkey/commit/5c671dd86db596ac2ea88a60bebf8d4505b4b8fa))


### Bug Fixes

* **console:** console.assert() logs on failure, not on success ([#318](https://github.com/bytecodealliance/StarlingMonkey/issues/318)) ([f5a7adc](https://github.com/bytecodealliance/StarlingMonkey/commit/f5a7adcae0f2864e53b1642d23eff8c401160922))
* Correct URL finalizer for when the URL is undefined ([#336](https://github.com/bytecodealliance/StarlingMonkey/issues/336)) ([fe2c92e](https://github.com/bytecodealliance/StarlingMonkey/commit/fe2c92e4a14e7a4ad64bd0d58df8ce1dffb8827f))
* **crypto:** Copy HMAC bytes into a new std::vector, to avoid a use-after-free ([#342](https://github.com/bytecodealliance/StarlingMonkey/issues/342)) ([d3d8125](https://github.com/bytecodealliance/StarlingMonkey/commit/d3d8125b3eed1651c1f20a51bc901577bd145f90))
* **crypto:** Fix bug in canOnlySignOrVerify logic. Current version checks for sign|verify, but not exclusively those flags ([#332](https://github.com/bytecodealliance/StarlingMonkey/issues/332)) ([d7ba2ea](https://github.com/bytecodealliance/StarlingMonkey/commit/d7ba2ea306a0df1baf875f5e1000e85153adbf00))
* **crypto:** throw DataError, not TypeError, for JWK missing kty ([f7d56e1](https://github.com/bytecodealliance/StarlingMonkey/commit/f7d56e146e577039e9788f5da30d2c2d54e5a837))
* **crypto:** Throw DataError, not TypeError, for JWK missing kty ([#328](https://github.com/bytecodealliance/StarlingMonkey/issues/328)) ([f7d56e1](https://github.com/bytecodealliance/StarlingMonkey/commit/f7d56e146e577039e9788f5da30d2c2d54e5a837))
* **crypto:** Treat undefined JWK members as absent, not "undefined" ([#333](https://github.com/bytecodealliance/StarlingMonkey/issues/333)) ([7dc6aa9](https://github.com/bytecodealliance/StarlingMonkey/commit/7dc6aa9016bf3e3e6747038c32dcf86f821e3f3a))
* **fetch:** body.blob() sets Blob.type from Content-Type header ([#313](https://github.com/bytecodealliance/StarlingMonkey/issues/313)) ([04721e3](https://github.com/bytecodealliance/StarlingMonkey/commit/04721e3ab946bd77e9ad9de055efa1ef809b545d))
* Fix CryptoKeyUsages::isSuperSetOf ([#347](https://github.com/bytecodealliance/StarlingMonkey/issues/347)) ([ab43f2c](https://github.com/bytecodealliance/StarlingMonkey/commit/ab43f2c4f274f9b43acf41de19a38c52746c29dc))
* **form-data:** preserve leading BOM in multipart text parts ([#317](https://github.com/bytecodealliance/StarlingMonkey/issues/317)) ([17c0e12](https://github.com/bytecodealliance/StarlingMonkey/commit/17c0e12bcdb324b1b55445f10900c8326eee1aa8))
* handle any sequence in AbortSignal ([#310](https://github.com/bytecodealliance/StarlingMonkey/issues/310)) ([f74fb25](https://github.com/bytecodealliance/StarlingMonkey/commit/f74fb2547e3bc6a275366ecbb4dc80e2f4121b4f))
* Make boundary parameter of multi-part form data requests safe for use in Content-Type headers ([#335](https://github.com/bytecodealliance/StarlingMonkey/issues/335)) ([a46051a](https://github.com/bytecodealliance/StarlingMonkey/commit/a46051ab379559cb2fa85760a387eaf3f75c4681))
* **url:** validate name in URLSearchParams.append() ([#320](https://github.com/bytecodealliance/StarlingMonkey/issues/320)) ([fb47e0e](https://github.com/bytecodealliance/StarlingMonkey/commit/fb47e0e771fb8538b8cf2a41c24e534cca518e44))

## [0.3.0](https://github.com/bytecodealliance/StarlingMonkey/compare/starlingmonkey-v0.2.1...starlingmonkey-v0.3.0) (2026-03-05)


### Features

* reenable weval patches ([#303](https://github.com/bytecodealliance/StarlingMonkey/issues/303)) ([643aa45](https://github.com/bytecodealliance/StarlingMonkey/commit/643aa451947694ba8cbf2e51cb2b63d7bc972d92))
* update wasi to 0.2.10 ([#300](https://github.com/bytecodealliance/StarlingMonkey/issues/300)) ([c0873b7](https://github.com/bytecodealliance/StarlingMonkey/commit/c0873b74b728898dc91311fc75ea2f27c154f5ae))
* **url:** implement `URLSearchParams.size` property ([#296](https://github.com/bytecodealliance/StarlingMonkey/issues/296)) ([27d1d5d](https://github.com/bytecodealliance/StarlingMonkey/commit/27d1d5d5126c475d948aaadffed6c543758e3b73))


### Bug Fixes

* aarch64-&gt;arm64 in wasi-sdk download url ([#302](https://github.com/bytecodealliance/StarlingMonkey/issues/302)) ([6ff0d0d](https://github.com/bytecodealliance/StarlingMonkey/commit/6ff0d0d0bdf08192ecb7826a9f27cf3098980a80))
* **ci:** add weval artifacts to the release ([#304](https://github.com/bytecodealliance/StarlingMonkey/issues/304)) ([1614930](https://github.com/bytecodealliance/StarlingMonkey/commit/161493015f735195d4795cf07f025e44d26a5396))
* **ci:** Fix release-please setup ([#282](https://github.com/bytecodealliance/StarlingMonkey/issues/282)) ([9d9a34b](https://github.com/bytecodealliance/StarlingMonkey/commit/9d9a34b9a1de6c5fedb65d0a44b77677bf02b9bc))
* **ci:** Unify release-please CI workflows ([#284](https://github.com/bytecodealliance/StarlingMonkey/issues/284)) ([c5f80bd](https://github.com/bytecodealliance/StarlingMonkey/commit/c5f80bd82209913141723f14016ef4157daaf964))
* **debugger:** Fix path normalization in debugger sourcemaps handling ([#279](https://github.com/bytecodealliance/StarlingMonkey/issues/279)) ([afcf222](https://github.com/bytecodealliance/StarlingMonkey/commit/afcf222f512eb211d1b29d7a427fc8db6dd27f84))
* Prevent `URLSearchParams.toString()` from returning unencoded params when not modified ([#292](https://github.com/bytecodealliance/StarlingMonkey/issues/292)) ([a2ddae3](https://github.com/bytecodealliance/StarlingMonkey/commit/a2ddae3d463c61437fafc490308016fbc2a53cdd))
* **url:** allow `SpecSlice` to hold empty strings ([#293](https://github.com/bytecodealliance/StarlingMonkey/issues/293)) ([faa9114](https://github.com/bytecodealliance/StarlingMonkey/commit/faa9114ac16b3ba665d7863915f7edb866b91248))
* **url:** fix leaky `Drop`s for `SpecString` and `CVec` ([#294](https://github.com/bytecodealliance/StarlingMonkey/issues/294)) ([51d5388](https://github.com/bytecodealliance/StarlingMonkey/commit/51d5388c48811688329bb5fd2a13384574ac6cfd))
* **url:** make URLSearchParams record constructor spec compliant ([#295](https://github.com/bytecodealliance/StarlingMonkey/issues/295)) ([d591115](https://github.com/bytecodealliance/StarlingMonkey/commit/d59111599472cf2cd921cde323847824bea4a8a8))

## [0.2.1](https://github.com/bytecodealliance/StarlingMonkey/compare/v0.2.0...v0.2.1) (2025-10-15)


### Features

* add support for setting initialization-time script location ([176ccdd](https://github.com/bytecodealliance/StarlingMonkey/commit/176ccddf25787ea2e24fceb225bc0935719ce55b))
* **crypto:** Add SPKI format support for ECDSA and RSA keys ([#277](https://github.com/bytecodealliance/StarlingMonkey/issues/277)) ([0a64399](https://github.com/bytecodealliance/StarlingMonkey/commit/0a643990a5664623c0f56d36ee5f2060df340ca4))


### Bug Fixes

* **ci:** build starling target in release job ([#271](https://github.com/bytecodealliance/StarlingMonkey/issues/271)) ([d360913](https://github.com/bytecodealliance/StarlingMonkey/commit/d360913a650b0f25ce52459008dca352948d89db))
* deprecation warning in panic hook ([#272](https://github.com/bytecodealliance/StarlingMonkey/issues/272)) ([66dd74c](https://github.com/bytecodealliance/StarlingMonkey/commit/66dd74c5e60fec833ede4d6ffaa84d2a7b6962f6))

## [0.2.0](https://github.com/bytecodealliance/StarlingMonkey/compare/v0.1.0...v0.2.0) (2025-08-29)


### Features

* **crypto:** add support for PKCS[#8](https://github.com/bytecodealliance/StarlingMonkey/issues/8) key import ([#251](https://github.com/bytecodealliance/StarlingMonkey/issues/251)) ([059d09a](https://github.com/bytecodealliance/StarlingMonkey/commit/059d09af07d4a32aec463855dae1dcec226f4d45))
* **dx:** add default message for missing handler ([#264](https://github.com/bytecodealliance/StarlingMonkey/issues/264)) ([58b6042](https://github.com/bytecodealliance/StarlingMonkey/commit/58b604204e5423d04e22a7be0b86747ec691b7cd))
* implement AbortController and AbortSignal ([#240](https://github.com/bytecodealliance/StarlingMonkey/issues/240)) ([215b1d9](https://github.com/bytecodealliance/StarlingMonkey/commit/215b1d9acf14ad16a17541d897510a6ddf8ec31c))

## 0.1.0 (2025-08-06)

While this is the first tagged release in this repository, StarlingMonkey build artifacts have been distributed as part of [ComponentizJS](https://github.com/bytecodealliance/ComponentizeJS) releases for some time.

This release is based on [SpiderMonkey](https://spidermonkey.dev/) version 127 and in addition to SpiderMonkey's JavaScript support includes a wide range of web builtins, including:

* **Console**: `console`
* **Crypto**: (A subset of) `SubtleCrypto`, `Crypto`, `crypto`, `CryptoKey`
* **Encoding**: `TextEncoder`, `TextDecoder`, `CompressionStream`, `DecompressionStream`
* **Fetch**: `fetch`, `Request`, `Response`, `Headers`
* **Forms, Files, and Blobs**: `FormData`, `MultipartFormData`, `File`, `Blob`
* **Legacy Encoding**: `atob`, `btoa`, `decodeURI`, `encodeURI`, `decodeURIComponent`, `encodeURIComponent`
* **Location**: `WorkerLocation`, `location`
* **Performance**: `Performance`
* **Streams**: `ReadableStream`, `ReadableStreamBYOBReader`, `ReadableStreamBYOBRequest`, `ReadableStreamDefaultReader`, `ReadableStreamDefaultController`, `ReadableByteStreamController`, `WritableStream`, `ByteLengthQueuingStrategy`, `CountQueuingStrategy`, `TransformStream`
* **Structured Clone**: `structuredClone`
* **Task**: `queueMicrotask`, `setInterval` `setTimeout` `clearInterval` `clearTimeout`
* **URL**: `URL`, `URLSearchParams`

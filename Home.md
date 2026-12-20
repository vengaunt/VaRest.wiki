# VaRest

VaRest is an Unreal Engine plugin for HTTP and JSON. Requests, JSON objects, and JSON values are Blueprint types, so a REST call does not need C++.

Vladimir Alyamkin created the original VaRest and now develops [VaRest 2.x](https://github.com/ufna/VaRest), which requires C++ integration and is not a drop-in upgrade for existing Blueprint nodes and events. With his permission, [Ziya Bahceci](https://www.ziyabahceci.com) maintains the original VaRest 1.x Blueprint API in this fork.

* [Fab listing](https://www.fab.com/listings/5b751595-fe3e-4e85-b217-9b5496ab6d3f)
* [GitHub](https://github.com/vengaunt/VaRest)
* Contact: [ziyabahceci@proton.me](mailto:ziyabahceci@proton.me)

![VaRest](images/varest-thumb.png)

![VaRest in the editor](images/screenshot.jpg)

VaRest is released under the MIT license.

## Documentation

* [[Encoding and Decoding JSON]]
* [[Read top-level arrays]]
* [[Non-trusted connections]]

## Install

For **Unreal Engine 5.9**, use the [`develop` branch](https://github.com/vengaunt/VaRest/tree/develop). For **Unreal Engine 5.8**, use the [`v1.2.0` release](https://github.com/vengaunt/VaRest/releases/tag/v1.2.0).

Copy the plugin source for your engine version into your project's `Plugins` folder, enable **VaRest**, and restart the editor.

Select the source that matches your engine version:

| Source | Unreal Engine |
| --- | --- |
| [`develop`](https://github.com/vengaunt/VaRest/tree/develop) | 5.9 |
| [`v1.2.0`](https://github.com/vengaunt/VaRest/releases/tag/v1.2.0) | 5.8 |
| `origin/5.5` | 5.5 |
| `5.4` | 5.4 |
| `5.0` | 5.0 |
| `4.27` through `4.19` | the version in the branch name |

Support for Unreal Engine 5.6 and 5.7 was added in earlier updates. The plugin modules are allowed on Win64, Linux, Mac, Oculus, iOS, and Android.

## Make a request

1. **Construct Json Request**, or **Construct Json Request (Empty)**.
2. Set the verb (`GET`, `POST`, `PUT`, `DELETE`, or a custom verb) and the content type (JSON, `x-www-form-urlencoded` in the URL or body, or binary).
3. Fill the request object when the call has a body.
4. Start it with **Process URL**, or with **Apply URL** when you want a latent node.
5. Read the result on **On Request Complete**. **On Request Fail** runs when the HTTP call fails.

**Call URL** is the short form: URL, verb, content type, JSON object, and a callback.

**Get Status** reports `NotStarted`, `Processing`, `Failed`, `Failed_ConnectionError`, or `Succeeded`.

On `develop`, a request that is still running is cancelled when its world tears down. That includes stopping Play In Editor, changing levels, and exiting the game. The success and fail callbacks do not run in that case.

## Features

* HTTP and HTTPS, with the verbs and content types above
* JSON objects and values, including nested objects, arrays, and strings
* Completion events and latent nodes
* Helpers to build values, decode a string, and load JSON from a file
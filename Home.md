# VaRest

VaRest is an Unreal Engine plugin for HTTP and JSON. Requests, JSON objects, and JSON values are Blueprint types, so a REST call does not need C++.

The original plugin was created by Vladimir Alyamkin. That repository is archived. With his permission, [Ziya Bahceci](https://www.ziyabahceci.com) maintains this continuation.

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

`develop` targets **Unreal Engine 5.8**. Copy that branch into your project's `Plugins` folder, enable **VaRest**, and restart the editor.

Older engine lines are on their own branches:

| Branch | Unreal Engine |
| --- | --- |
| `develop` | 5.8 |
| `origin/5.5` | 5.5 |
| `5.4` | 5.4 |
| `5.0` | 5.0 |
| `4.27` through `4.19` | the version in the branch name |

5.6 and 5.7 were added on the way to the current 5.8 update. The plugin modules are allowed on Win64, Linux, Mac, Oculus, iOS, and Android.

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
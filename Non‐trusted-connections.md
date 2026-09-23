# Non-trusted connections

Unreal rejects untrusted certificates and plain HTTP on some platforms. Use that only for a server you control.

## Android and desktop

In `Config/DefaultEngine.ini`:

```ini
[HTTP]
bVerifyPeer=false
```

Older UE4 notes set `FCurlHttpManager::CurlRequestOptions.bVerifyPeer` in C++. Current engine versions read `bVerifyPeer` from that config section instead.

## iOS

iOS App Transport Security blocks insecure HTTP unless the app's plist allows it. In Project Settings, under iOS, **Additional Plist Data** takes XML.

Allow one domain and its subdomains:

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSExceptionDomains</key>
    <dict>
        <key>test.com</key>
        <dict>
            <key>NSExceptionAllowsInsecureHTTPLoads</key>
            <true/>
            <key>NSIncludesSubdomains</key>
            <true/>
        </dict>
    </dict>
</dict>
```

Replace `test.com` with your host.

![Additional Plist Data in iOS project settings](images/ios-plist.png)

To allow insecure HTTP for every domain, the same field can contain:

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

An exception domain is the narrower of the two.
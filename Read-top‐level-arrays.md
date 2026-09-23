# Read top-level arrays

**Decode Json** fills a JSON object. A payload that is only an array, such as `[{...}, {...}]`, is not an object, so that node will not accept it.

**Decode Json Value** will. Pass the response string to it, then call **As Array** on the returned value.

If you want the array inside an object instead, wrap the body before decoding:

```json
{"myarray": <original array text>}
# RemoveHandwriting API Examples

Use the RemoveHandwriting REST API to remove handwritten marks from scanned worksheets and other document images. This repository contains client examples, not the source code for the service.

[API reference](https://removehandwriting.com/api-doc) · [OpenAPI JSON](https://removehandwriting.com/api-doc-openapi.json) · [Postman workspace](https://www.postman.com/removehandwriting/removehandwriting-developer-api/overview)

## Python quickstart

Use Python 3.8+ with no third-party dependencies. Set RHW_API_BASE_URL to the dedicated HTTPS origin supplied with your API plan, and RHW_API_TOKEN to the raw token. Keep the token in an environment variable or secret manager, never in Git. Live requests may consume API credits.

~~~bash
python3 - worksheet.jpg cleaned.jpg <<'PY'
import base64
import json
import os
import sys
from pathlib import Path
from urllib.error import HTTPError, URLError
from urllib.parse import urlsplit
from urllib.request import HTTPRedirectHandler, Request, build_opener

class NoRedirect(HTTPRedirectHandler):
    def redirect_request(self, req, fp, code, msg, headers, newurl):
        return None

source, target = map(Path, sys.argv[1:])
base = os.environ.get('RHW_API_BASE_URL', '').strip().rstrip('/')
token = os.environ.get('RHW_API_TOKEN', '').strip()
url = urlsplit(base)
if (url.scheme != 'https' or not url.hostname or url.username is not None
        or url.path or url.query or url.fragment or not token):
    raise SystemExit('Set RHW_API_BASE_URL to your dedicated HTTPS origin and RHW_API_TOKEN to your raw token.')
if target.exists():
    raise SystemExit('Choose an output file that does not already exist.')

payload = {
    'media_id': base64.b64encode(source.read_bytes()).decode('ascii'),
    'keep_distortion': False,
    'keep_ori': True,
}
request = Request(base + '/cleanup', method='POST',
                  data=json.dumps(payload).encode('utf-8'), headers={
                      'Authorization': 'Bearer ' + token,
                      'Content-Type': 'application/json; charset=UTF-8',
                  })
try:
    with build_opener(NoRedirect()).open(request, timeout=60) as response:
        result = json.load(response)
except HTTPError as error:
    try:
        code = json.load(error).get('code')
    except (ValueError, AttributeError):
        code = None
    raise SystemExit(f'HTTP {error.code}; API code: {code}') from None
except (URLError, TimeoutError):
    raise SystemExit('Could not reach the API or the request timed out.') from None

if result.get('code') != 0:
    raise SystemExit(f"API error code: {result.get('code')}")
image = base64.b64decode(result['data']['data']['mediaId'], validate=True)
with target.open('xb') as output:
    output.write(image)
print(f'Saved {target}')
PY
~~~

## Integration notes

- Send an image rather than a PDF. The API documentation recommends an image below 5 MB with its longest side below 4,000 px. The media_id field takes raw Base64, without the data URL prefix.
- Set keep_distortion to false to correct distortion, or true to preserve geometry. Set keep_ori to true to keep the uploaded orientation.
- A successful response has code 0 and returns Base64 image bytes at data.data.mediaId. For nonzero codes, consult the error table in the API reference.

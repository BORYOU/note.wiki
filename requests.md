# Requests

## Installation

&gt;&gt;&gt; pip install requests

## Quick start

    <span class="hljs-prompt">>>></span> import requests
    <span class="hljs-prompt">>>></span> r = requests.get(<span class="hljs-string">'http://api.github.com/events'</span>)
    `</pre>

    Response object

    <pre>`>>> r = requests.<span class="hljs-function"><span class="hljs-title">post</span><span class="hljs-params">(<span class="hljs-string">'http://httpbin.org/post'</span>, data = {<span class="hljs-string">'key'</span>:<span class="hljs-string">'value'</span>})</span></span>
    >>> r = requests.<span class="hljs-function"><span class="hljs-title">put</span><span class="hljs-params">(<span class="hljs-string">'http://httpbin.org/put'</span>, data = {<span class="hljs-string">'key'</span>:<span class="hljs-string">'value'</span>})</span></span>
    >>> r = requests.<span class="hljs-function"><span class="hljs-title">delete</span><span class="hljs-params">(<span class="hljs-string">'http://httpbin.org/delete'</span>)</span></span>
    >>> r = requests.<span class="hljs-function"><span class="hljs-title">head</span><span class="hljs-params">(<span class="hljs-string">'http://httpbin.org/get'</span>)</span></span>
    >>> r = requests.<span class="hljs-function"><span class="hljs-title">options</span><span class="hljs-params">(<span class="hljs-string">'http://httpbin.org/get'</span>)</span></span>
    `</pre>

    * * *

    ### send data

    send some sort of data in the URL's query string, requests allows to provide these argument as a dictionary using _params_ argument:

    <pre>`<span class="hljs-prompt">>>></span> payload = {<span class="hljs-string">'key1'</span><span class="hljs-symbol">:<span class="hljs-string">'value1'</span></span>, <span class="hljs-string">'key2'</span><span class="hljs-symbol">:<span class="hljs-string">'value2'</span></span>}
    <span class="hljs-prompt">>>></span> r = requests.get(<span class="hljs-string">'http://httpbin.org/get'</span>, params=payload)
    <span class="hljs-prompt">>>></span> print(r.url)
    <span class="hljs-symbol">http:</span>/<span class="hljs-regexp">/httpbin.org/get</span>?key2=value2&key1=value1
    `</pre>

    pass a list of items as a value:

    <pre>`<span class="hljs-prompt">>>></span> payload = {<span class="hljs-string">'key1'</span><span class="hljs-symbol">:<span class="hljs-string">'value1'</span></span>, <span class="hljs-string">'key2'</span><span class="hljs-symbol">:</span> [<span class="hljs-string">'value2'</span>,<span class="hljs-string">'value3'</span>]}
    <span class="hljs-prompt">>>></span> r = requests.get(<span class="hljs-string">'http://httpbin.org/get'</span>, params=payload)
    <span class="hljs-prompt">>>></span>print(r.url)
    <span class="hljs-symbol">http:</span>/<span class="hljs-regexp">/httpbin.org/get</span>?key1=value1&key2=value2&key2=value3
    `</pre>

    * * *

    ### read content of response:

    <pre>`>>> r = requests.<span class="hljs-function"><span class="hljs-title">get</span><span class="hljs-params">(<span class="hljs-string">'https://api.github.com/events'</span>)</span></span>
    >>> r<span class="hljs-class">.text</span>
    u<span class="hljs-string">'[{"repository":{"open\_issues":0,"url":"https//github.com/...</span>
    `</pre>

    Requests will automatically decode content from server, guesses about the encoding, used when you access r.text.

    <pre>`<span class="hljs-prompt">>>></span> r.encoding
    <span class="hljs-string">'utf-8'</span>
    <span class="hljs-prompt">>>></span> r.encoding = <span class="hljs-string">'IOS-8859-1'</span>
    `</pre>

    should find the encoding by r.content, set r.encoding

    * * *

    ### Binary Response Content

    gzip: gzip是一种数据格式，默认使用deflate算法压缩data部分，Gzip是一种流行的文件压缩算法，
    压缩纯文本文件大约减少70%以上大小。

    deflate: 同时使用LZ77算法和哈夫曼编码(Huffman Coding)的一个无损数据压缩算法。定义在RFC1951规范中。

    web服务器处理http压缩: 

1.  Web服务器接收请求后，检查浏览器是否支持HTTP压缩（Accept-Encoding信息）
2.  若支持，检查请求文件后缀名
3.  若请求文件是HTML、CSS等静态文件，到压缩缓冲目录检查是否存在最新压缩文件
4.  若不存在，像浏览器返回未压缩请求文件，目录存放压缩
5.  若存在，返回该文件
6.  若动态，动态压缩内容返回浏览器，不存放目录
    <pre>`>>> r.content
    python <span class="hljs-number">3</span>: b'[{<span class="hljs-string">"respository"</span>:{<span class="hljs-string">"open.....</span>
    python <span class="hljs-number">2</span>: str
    >>> type(r.text)
    `</pre>

    unicode

    create an image from binary data:

    <pre>`<span class="hljs-prompt">>>> </span><span class="hljs-keyword">from</span> PIL <span class="hljs-keyword">import</span> Image

    <span class="hljs-prompt">>>> </span><span class="hljs-keyword">from</span> io <span class="hljs-keyword">import</span> BytesIO

    <span class="hljs-prompt">>>> </span>i = Image.open(BytesIO(r.content))
    `</pre>

    * * *

    ### Json Response Content

    builtin JSON decoder

    <pre>`<span class="hljs-prompt">>>> </span>r = requests.get(<span class="hljs-string">'https://api.github.com/events'</span>)

    <span class="hljs-prompt">>>> </span>r.json()

    [{<span class="hljs-string">u'repository'</span>: {<span class="hljs-string">u'open\_iss....</span>
    `</pre>

    if decoding fail, raises an exception

    check a request is successful: use r.raise_for_status() or check r.status_code

    * * *

    ### Raw Response Content

    get raw socket response, set stream=True

    <pre>`>>> r = requests.<span class="hljs-function"><span class="hljs-title">get</span><span class="hljs-params">(<span class="hljs-string">'http://api.github.com/events'</span>, stream=True)</span></span>
    >>> r<span class="hljs-class">.raw</span>
    <requests<span class="hljs-class">.packages</span><span class="hljs-class">.urllib3</span><span class="hljs-class">.response</span><span class="hljs-class">.HTTPResponse</span> <span class="hljs-tag">object</span> at <span class="hljs-number">0</span>x101194810>
    >>> r<span class="hljs-class">.raw</span><span class="hljs-class">.read</span>(<span class="hljs-number">10</span>)
    <span class="hljs-string">'\x1f\x8b\x08x08\x00\x00\x00\x00\x00\x00\x03'</span>
    `</pre>

    In general, use a pattern to save what is being streamed to a file:

    <pre>`with <span class="hljs-function"><span class="hljs-title">open</span><span class="hljs-params">(filename,<span class="hljs-string">'wb'</span>)</span></span> as fd:
       <span class="hljs-keyword">for</span> chunk <span class="hljs-keyword">in</span> r.<span class="hljs-function"><span class="hljs-title">iter_content</span><span class="hljs-params">(chunk_size)</span></span>:
           fd.<span class="hljs-function"><span class="hljs-title">write</span><span class="hljs-params">(chunk)</span></span>
    `</pre>

    * * *

    ### Custom Headers

    add HTTP headers, pass in a _dict_ to the _headers_ parameter:

    <pre>`<span class="hljs-prompt">>>></span> url = <span class="hljs-string">"https://api.github.com/some/endpoint"</span>
    <span class="hljs-prompt">>>></span> headers = {<span class="hljs-string">'user-agent'</span><span class="hljs-symbol">:</span> <span class="hljs-string">'my-app/0.0.1'</span>}
    <span class="hljs-prompt">>>></span> r = requests.get(url, headers=headers}
    `</pre>

    all header values must be a string, bytestring or unicode, advised not unicode

    ### POST requests

    send some form-encoded data

    <pre>`>>> payload = {<span class="hljs-string">'key1'</span>: <span class="hljs-string">'value1'</span>, <span class="hljs-string">'key2'</span>: <span class="hljs-string">'value2'</span>}
    >>> print(r.text)
    {
       <span class="hljs-keyword">...</span>
       <span class="hljs-string">"form"</span>: {
          <span class="hljs-string">"key2"</span>: <span class="hljs-string">"value2"</span>,
          <span class="hljs-string">"key1"</span>: <span class="hljs-string">"value1"</span>
       },
       <span class="hljs-keyword">...</span>
    }
    `</pre>

    send data that is not form-encoded, pass in a _string_ instead of a _dict_

    example for accepts JSON-Encoded POST/PATCH data

    <pre>`<span class="hljs-prompt">>>></span> import json
    <span class="hljs-prompt">>>></span> url = <span class="hljs-string">'https://api.github.com/some/endpoint'</span>
    <span class="hljs-prompt">>>></span> payload = {<span class="hljs-string">'some'</span><span class="hljs-symbol">:</span> <span class="hljs-string">'data'</span>}
    <span class="hljs-prompt">>>></span> r = requests.post(url, data=json.dumps(payload))
    `</pre>

    can also directly using json parameter

    <pre>`<span class="hljs-prompt">>>></span> url = <span class="hljs-string">'https://api.github.com/some/endpoint'</span>
    <span class="hljs-prompt">>>></span> payload = {<span class="hljs-string">'some'</span><span class="hljs-symbol">:</span> <span class="hljs-string">'data'</span>}
    <span class="hljs-prompt">>>></span> r = requests.post(url, json=payloads)
    `</pre>

    * * *

    ### POST Multipart-Encoded File

    * * *

    ### Response Status Codes

    <pre>`>>> r = requests.<span class="hljs-function"><span class="hljs-title">get</span><span class="hljs-params">(<span class="hljs-string">'httpbin.org/get'</span>)</span></span>
    >>> r<span class="hljs-class">.stauts_code</span>
    <span class="hljs-number">200</span>
    >>> r<span class="hljs-class">.status_code</span> == requests<span class="hljs-class">.codes</span><span class="hljs-class">.ok</span>
    True

    >>> bad_r.<span class="hljs-function"><span class="hljs-title">raise_for_status</span><span class="hljs-params">()</span></span>
    Traceback ....
    >>> r.<span class="hljs-function"><span class="hljs-title">raise_for_status</span><span class="hljs-params">()</span></span>
    None
    `</pre>

    * * *

    ### Response Headers

    <pre>`<span class="hljs-prompt">>>></span> r.headers
    {
        <span class="hljs-string">'content-encoding'</span><span class="hljs-symbol">:</span> <span class="hljs-string">'gzip'</span>,
        <span class="hljs-string">'transfer-encoding'</span><span class="hljs-symbol">:</span> <span class="hljs-string">'chunked'</span>,
        <span class="hljs-string">'connection'</span><span class="hljs-symbol">:</span> <span class="hljs-string">'close'</span>,
        <span class="hljs-string">'server'</span><span class="hljs-symbol">:</span> <span class="hljs-string">'nginx/1.0.4'</span>,
        <span class="hljs-string">'x-runtime'</span><span class="hljs-symbol">:</span> <span class="hljs-string">'148ms'</span>,
        <span class="hljs-string">'etag'</span><span class="hljs-symbol">:</span> <span class="hljs-string">'"elca502697..."'</span>
        <span class="hljs-string">'content-type'</span><span class="hljs-symbol">:</span> <span class="hljs-string">'application/json'</span>
    }
    <span class="hljs-prompt">>>></span> r.headers[<span class="hljs-string">'content-type'</span>]
    <span class="hljs-string">'ap...'</span>
    `</pre>

    RFC7230, HTTP Header names are case-insensitive

    * * *

    ### Cookies

    access cookies

    <pre>`<span class="hljs-prompt">>>></span> url = <span class="hljs-string">'...'</span>
    <span class="hljs-prompt">>>></span> r = requests.get(url)
    <span class="hljs-prompt">>>></span> r.cookies[<span class="hljs-string">'example_cookie_name'</span>]
    <span class="hljs-string">'example_cookie_value'</span>
    `</pre>

    send cookies, using _cookies_ parameter

    <pre>`<span class="hljs-prompt">>>></span> 
    
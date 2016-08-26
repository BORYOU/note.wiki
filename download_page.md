## download\_page:

### headers:
	user\_agent = 'Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/52.0.2743.116 Safari/537.36'
	headers = dict()
	headers['user-agent'] = user\_agent
#### headers copy
	headers = {
    'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8',
    'Accept-Charset': 'UTF-8,*;q=0.5',
    'Accept-Encoding': 'gzip,deflate,sdch',
    'Accept-Language': 'en-US,en;q=0.8',
    'User-Agent': 'Mozilla/5.0 (X11; Linux x86_64; rv:13.0) Gecko/20100101 Firefox/13.0'
	}

### get response
	response = urllib.urlopen(urllib.Request(url,headers = headers), None)
	data = response.read()

### unzip
	def ungzip(data):
    	"""Decompresses data for Content-Encoding: gzip.
    	"""
    	from io import BytesIO
   		import gzip
    	buffer = BytesIO(data)
    	f = gzip.GzipFile(fileobj=buffer)
    	return f.read()

	def undeflate(data):
    	"""Decompresses data for Content-Encoding: deflate.
    	(the zlib compression is used.)
    	"""
    	import zlib
    	decompressobj = zlib.decompressobj(-zlib.MAX_WBITS)
    	return decompressobj.decompress(data)+decompressobj.flush()
    
	if response.info().get('Content-Encoding') == 'gzip':
		data = ungzip(data)
	elif response.info().get('Content-Encoding') == 'deflate':
		data = undeflate(data)

### decode
	def r1(pattern, text):
    	m = re.search(pattern, text)
    	if m:
        	return m.group(1)

	def get_decoded_html(url, faker = False):
    	response = get_response(url, faker)
    	data = response.data
    	charset = r1(r'charset=([\w-]+)', response.headers['content-type'])
    	if charset:
      	  return data.decode(charset, 'ignore')
    	else:
        	return data
 
 ### log
	import logging
    logging.debug('get_content: %s' % url)
    
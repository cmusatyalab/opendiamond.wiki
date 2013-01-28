# NewDataRetriever
# Adding a new dataretriever source

In order to search a data set, OpenDiamond uses source-specific dataretrievers to access the relevant objects. The following is a step-by-step example of adding a new data source so that we can search images directly from Flickr. Although the implementation here will be in Python, a dataretriever is a very simple HTTP server that could have been implemented in many different languages.

# Accessing the Flickr API

A dataretriever will at least have to provide a _scoped_ list of objects, so this is where we will start. Well, actually we start by finding an existing Python wrapper around the existing [Flickr web-services API](http://www.flickr.com/services/). A quick search gets us [Python Flickr API kit](http://stuvel.eu/projects/flickrapi) which is trivially installed with:
	
	easy_install flickrapi
	

The hard part is mostly done as we only have to wrap a simple HTTP server around this API:
	
	# flickr_store.py
	from urllib import unquote_plus
	import flickrapi
	
	api_key = 'xxxxxxxxxxxxx'
	flickr = flickrapi.FlickrAPI(api_key)
	
	def scope_app(environ, start_response):
	  search_params = {} # parsed query string
	  qs = environ.get('QUERY_STRING', "").split('&')
	  ql = [ map(unquote_plus, comp.split('=', 1)) for comp in qs if '=' in comp ]
	  search_params.update(ql)
	 
	  search_params['media'] = "photos"
	  search_params['sort'] = "date-posted-asc"
	
	  start_reponse("200 OK", [('Content-Type', "text/xml")])
	  return FlickrListObjs(search_params)
	
	def FlickrListObjs(search_params):
	  yield '<?xml version="1.0" encoding="UTF-8" ?>\n'
	  yield '<objectlist>\n'
	  while True:
	    photos = flickr.photos_search(**search_params).find('photos')
	
	    for photo in photos.findall('photo'):
	      sizes = flickr.photos_getsizes(photo_id=photo.attrib['id']).find('sizes')
	  
	      for img in sizes.findall('size'):
	        if img.attrib['label'] != 'Medium': continue
	        yield '<count adjust="1"/><object src="%s"/>\n' % img.attrib['source']
	
	    page = int(photos.attrib['page'])
	    pages = int(photos.attrib['pages'])
	    if page >= pages: break
	    search_params['page'] = page + 1
	  yield '</objectlist>'
	

Finally we write some code to wrap this into a simple HTTP server:
	
	# dataretriever.py
	from paste import httpserver
	from dataretriever.util import DataRetriever
	import flickr_store
	
	app = DataRetriever({
	  'flickr': flickr_store.scope_app,
	})
	httpserver.serve(app, host="127.0.0.1", port="5873")
	

At this point the dataretriever is fully functional, it returns a scoped list of objects which direct diamondd to fetch the images directly from the Flickr server. We can test the resulting application as follows:
	
	./dataretriever.py &
	wget -O- http://localhost:5873/flickr/?tags=ibizan
	

# Adding object attributes

A disadvantage is that we are mapping object identifiers to object locations through the Flickr API even for objects that may be dropped by Diamond's result cache. Another issue is that we are unable to include additional metadata about the objects in a format that diamondd understands.

But our dataretriever can be trivially extended to also handle the fetches for individual photos:
	
	# flickr_store.py
	from urllib2 import urlopen
	from wsgiref.util import shift_path_info
	...
	
	def scope_app(environ, start_response):
	  root = shift_path_info(environ)
	  if root == 'obj':
	    return object_app(environ, start_response)
	...
	
	def FlickrListObjs(search_params):
	...
	  while True:
	    photos = flickr.photos_search(**search_params).find('photos')
	
	    for photo in photos.findall('photo'):
	      yield '<count adjust="1"/><object src="obj/%s"/>\n' % photo.attrib['id']
	
	    page = int(photos.attrib['page'])
	    pages = int(photos.attrib['pages'])
	    if page >= pages: break
	    search_params['page'] = page + 1
	...
	
	def object_app(environ, start_response):
	  photo_id = environ['PATH_INFO'][1:]
	
	  sizes = flickr.photos_getsizes(photo_id=photo_id).find('sizes')
	  for img in sizes:
	    url = img.attrib['source']
	    if img.attrib['label'] == 'Medium':
	      break
	
	  obj = urlopen(url)
	  headers = [ # copy some headers for caching purposes
	    ('Content-Length', obj.headers['Content-Length']),
	    ('Content-Type',   obj.headers['Content-Type']),
	    ('Last-Modified',  obj.headers['Last-Modified']),
	  ]
	  start_response("200 OK", headers)
	  return environ['wsgi.file_wrapper'](obj, 65536)
	

Finally we can fetch some of the additional meta-date and include it in the returned result. One thing we have to look out for is that we pass attributes to diamondd as an HTTP header, which introduces some restrictions on control characters and such so we pass the potentially UTF-8 encoded data from Flickr.getinfo through a function that aggressively strips any non-ASCII and control characters.
	
	def object_app(environ, start_response):
	...
	  info = flickr.photos_getinfo(photo_id=photo_id).find('photo')
	  title = info.find('title').text or ''
	  desc = info.find('description').text or ''
	  date_taken = info.find('dates').attrib['taken']
	  tags = ",".join(tag.text for tag in info.find('tags').findall('tag')) or ''
	
	  headers = [
	...
	    ('x-attr-title',            http_strip(title)),
	    ('x-attr-description',      http_strip(desc)),
	    ('x-attr-date-taken',       http_strip(date_taken)),
	    ('x-attr-tags',             http_strip(tags)),
	  ]
	  start_response("200 OK", headers)
	  return environ['wsgi.file_wrapper'](obj, 65536)
	
	from string import maketrans
	control_chars = [ chr(x) for x in range(32) ] + ['\x7f']
	stripcontrol = maketrans(''.join(control_chars), " " * len(control_chars))
	
	def http_strip(text):
	  return text.encode('ascii', 'replace').translate(stripcontrol)
	
	

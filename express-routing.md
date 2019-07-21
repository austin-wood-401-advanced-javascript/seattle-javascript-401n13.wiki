Express routing is a super useful tool that we have been using since 301. It allows us to use built in methods on express() that we attach to app and use by calling them like so  app.get('/endpoint', callback, callback). Express makes it easier for us to make these routes and easily attach callbacks to them that will handle the data coming in or going out to parse and make manageable. 

One of these needs to be used in a route so that the request-response cycle can finish and the client isn't left
Express routing methods: 
res.download - prompt a file to download
red.end - send nothing and end the cycle
res.json - send a json file
res.jsonp - send a json file with jsonp support
res.redirect - redirect
res.render - render a template (like ejs)
red.send - general response
res.rendFile - send a file
res.sendstatus - sends the status code and the body back to the server
# What are service workers?
Service workers are a script that runs in the background of your browser. The workers sit between your browser and the web app. You can do a cool set of things with them and the future looks very promising in terms of upcoming features.
Before service workers you had appCache, there were some issues with this API that the service workers dont have.

# What can you do with service workers and what are it's features?

## Offline support
Yup thats right, since the workers are a script living between your app and the browser they can still operate even when the client side has no connection. With the service workers you can determine what should happen when the connection goes down.
Another nice feature is that a serviceworker can intercept requests from your page and decide what to do with that. You can for example choose to use cached pages instead of requesting a new one to boost performance.


## Push notifications
Just like a native app, you can send push notifications with service workers!

## feature detection
`if ('serviceWorker' in navigator) {`

Will detect if service workers are supported before registering one.

# Life cycle of a service worker
Every service worker has a life cycle, and this is a diffrent one then the one on your web page.
First the service workers registers with JavaScript. This triggers the install phase, in most cases this means caching some static files like the offline page. After this the activation step follows, this step makes sure the service workers controls all the pages. The image below here shows how the cycle looks like visualized (picture by google developers, link below).

![sw-lifecycle](https://user-images.githubusercontent.com/43336468/85407447-82426300-b563-11ea-9a7b-ce0ec8c3a0ff.png)

# What do you need for a service worker?
To have a service worker up and running you need to make sure that it runs at a HTTPS domain. This is to make sure the service worker doesnt fall in the wrong hands. Note that during developing stage a service worker will work on localhost.

Also some browsers might not support it (yet). Firefox, Chrome, Opera are supporting service workers as of now. Edge and Safari are working on it in future updates.

# How to use a service worker?
Here is how: Just like in the life cycle you have to register it like so:


```javascript
if ('serviceWorker' in navigator) {
  window.addEventListener('load', function() {
    navigator.serviceWorker.register('/sw.js').then(function(registration) {
      // Registration was successful
      console.log('ServiceWorker registration successful with scope: ', registration.scope);
    }, function(err) {
      // registration failed :(
      console.log('ServiceWorker registration failed: ', err);
    });
  });
}
```

This code basicly checks if your browser support service workers and if so registers it.

After this you install the service worker:

`self.addEventListener('install', function(event) {
  // Perform install steps
});
`

In here you can cache important static files like CSS, offline page etc. like this:

```javascript
var CACHE_NAME = 'my-site-cache-v1';
var urlsToCache = [
  '/',
  '/styles/main.css',
  '/script/main.js'
];
self.addEventListener('install', function(event) {
  // Perform install steps
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(function(cache) {
        console.log('Opened cache');
        return cache.addAll(urlsToCache);
      })
  );
});
```

When all is up and running you want to give returns with your cached files. This block of code shows you how to:

```javascript
self.addEventListener('fetch', function(event) {
  event.respondWith(
    caches.match(event.request)
      .then(function(response) {
        // Cache hit - return response
        if (response) {
          return response;
        }
        return fetch(event.request);
      }
    )
  );
});
```

Those are the basics of a service worker. To learn more about them check the links below!
* Dont forget to follow and fork if you like the content!


# Resources
[Google developers](https://developers.google.com/web/fundamentals/primers/service-workers)
[MDN](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers)
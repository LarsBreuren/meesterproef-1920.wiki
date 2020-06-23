# What are service workers?
Service workers are a script that runs in the background of your browser. The workers sit between your browser and the web app. You can do a cool set of things with them and the future looks very promising in terms of upcoming features.
Before service workers you had appCache, there were some issues with this API that the service workers dont have.

# What can you do with service workers and what are it's features?

## Offline support
Yup thats right, since the workers are a script living between your app and the browser they can still operate even when the client side has no connection. With the service workers you can determine what should happen when the connection goes down.

## Push notifications
Just like a native app, you can send push notifications with service workers!

## feature detection
`if ('serviceWorker' in navigator) {`

Will detect if service workers are supported before registering one.

# Life cycle of a service worker
Every service worker has a life cycle, and this is a diffrent one then the one on your web page.
First the service workers registers with JavaScript. This triggers the install phase, in most cases this means caching some static files like the offline page. After this the activation step follows, this step makes sure the service workers controls all the pages. The image below here shows how the cycle looks like visualized (picture by google developers, link below).

![sw-lifecycle](https://user-images.githubusercontent.com/43336468/85407447-82426300-b563-11ea-9a7b-ce0ec8c3a0ff.png)



# Resources
[Google developers](https://developers.google.com/web/fundamentals/primers/service-workers)
[MDN](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers)
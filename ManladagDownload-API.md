***

# Class ManladagDownload extends [EventEmitter](https://nodejs.org/api/events.html#events_class_eventemitter)
this instance allows you to get a lot of information about a chapter download as well as to listen to different events that may occur such as the interruption of a chapter download.
### Properties
* [site](#url:string)
* url
* manga
* chapter
* pagesUrl
* dirDownload
### Methods
* start(maxRestart)
* restart()
* abort()
* setMlagPtah(filename)
* getMlagPath()
* setOnDownloadPageStartedListener(listener)
* setOnDownloadPageFinishedListener(listener)
* setOnDownloadPageErrorListener(listener)
* setOnDownloadChapterStartedListener(listener)
* setOnDownloadChapterFinishedListener(listener)
* setOnDownloadChapterErrorListener(listener)
* setOnDownloadChapterRestartedListener(listener)
* setOnDownloadChapterAbortedListener(listener)

## Properties
### url:string

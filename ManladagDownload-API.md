***

# Class ManladagDownload extends [EventEmitter](https://nodejs.org/api/events.html#events_class_eventemitter)
this instance allows you to get a lot of information about a chapter download as well as to listen to different events that may occur such as the interruption of a chapter download.
### Properties
* [site](#site)
* [url](#url)
* [manga](#manga)
* [chapter](chapter)
* [pagesUrl](#pagesUrl)
* [dirDownload](#dirDownload)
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
### site
```typescript
readonly site: string
```
The name of source's site
### url
```typescript
readonly url: string
```
The source's url
### manga
```typescript
readonly manga: manga
```
The manga that will be downloaded
### chapter
```typescript
readonly chapter: number
```
The chaper of the given manga that will be downloaded
### pagesUrl
```typescript
readonly pagesUrl: string[]
```
All pages Url
### dirDownload
```typescript
readonly dirDownload: string
```
The directory where the pages will be downloaded


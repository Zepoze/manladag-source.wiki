
***

# Class ManladagSource
### Properties
* site
* url
* mangas
* downloadEvents

### Methods
* getNumberPageChapter(manga,chapter)
* getUrlPages(manga,chapter)
* getLastChapter(manga)
* chapterIsAvailable(manga,chapter)
* downloadChapter(manga_key,chapter,dirDownload,flag,options)
* getManga(manga_key)
* setOnDownloadPageFinishedListener(listener)
* setOnDownloadPageStartedListener(listener)
* setOnDownloadPageErrorListener(listener)
* setOnDownloadChapterStartedListener(listener)
* setOnDownloadChapterFinishedListener(listener)
* setOnDownloadChapterErrorListener(listener)
* setOnDonwloadChapterAbortedListener(listener)
* setOnDonwloadChapterRestartedListener(listener)
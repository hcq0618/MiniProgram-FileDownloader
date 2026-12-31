# MiniProgram-FileDownloader
A download file lib for wechat mini program

1.fetch file cache if file cache existed , or else download file

2.use ES6

3.use LRU disc cache strategy , if disc cache space larger than 8M , will free 40% space

For Example:
```javascript
import { FileDownloader } from "file-downloader"
//or use require if u want

wx.showLoading({
  title: 'loading...',
});

let fileDownloader = new FileDownloader(fileCacheKey);
//or use var if u want

//fetch file cache if file cache existed, or else download file
fileDownloader.fetch(url, {
    success: function (filePath) {
      wx.hideLoading();
    },
    fail: function () {
      wx.hideLoading();
    }
  });

//remove file caches
fileDownloader.removeCaches();

```


## License

[MIT + No Capture License (MITNC-1.1)](License.txt)

This license covers only original material owned by hcq0618 in this revision. Third-party material and other contributors’ work remain subject to their own terms. Previously granted licenses are unchanged.

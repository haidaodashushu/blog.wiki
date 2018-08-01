首先贴上内存泄漏截图：
![](https://github.com/haidaodashushu/blog/blob/master/Screenshot_2018-08-01-18-38-14.png)
从图中可以看到，最顶层的PlayerBase$1.this$0持有了SubtitleController对象，进而持有了context对象，导致VideoView所在的Activity不能销毁。

1、一开始刚刚完成这个Activity是没有的，是在后面加上MediaController对象时，才发生的内存泄漏（庆幸）。<br>
2、接下来查看源码，发现设置MediaController的代码跟SubtitleController并没有直接的逻辑关系。<br>
3、点开PlayerBase$1右边的+号，
![](https://github.com/haidaodashushu/blog/blob/master/Screenshot_2018-08-01-18-56-49.png)<br>
继续分析：<br>
发现是IAppOpsCallBack对象持有了。该对象为跨进程使用。<br>

以下来自于猜测不过八九不离十<br>
4、设置了MediaController之后，MediaController会通过MediaPlayer获取视频相关信息。MediaPlayer中则通过SubtitleTrack获取一些视频信息，具体方法可以看selectOrDeselectTrack() -> selectOrDeselectInbandTrack(). <br>
5、SubtitleTrack会设置给SubtitleController，查看doSelectTrack(),可知道SubtitleTrack会持有SubtitleController中的timeProvider.<br>
6、该TimeProvider对象，其实是MediaPlayer中的mTimeProvider对象。<br>
7、这样PlayerBase中的跨进程通信APP_OPS_SERVICE,通过SubtitleTrack持有了TimeProvider对象，该对象持有了MediaPlayer对象，MediaPlayer对象持有了subTitleController对象，进而造成了这种泄漏关系。
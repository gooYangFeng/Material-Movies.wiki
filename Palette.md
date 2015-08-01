Android Material Design新增了一个新的库，可以从bitmap位图取出几个关键色． [Styling Android](https://blog.stylingandroid.com/)博客有一个４篇博文的系列专门讲这个新的调色板Palette库．

[Part 1](https://blog.stylingandroid.com/palette-part-1/)

[Part 2](https://blog.stylingandroid.com/palette-part-2/)

[Part 3](https://blog.stylingandroid.com/palette-part-3/)

[Part 4](https://blog.stylingandroid.com/palette-part-4/)

[Palette – the new API for Android](http://www.willowtreeapps.com/blog/palette-the-new-api-for-android/)

第一部分的源码在这[here](https://bitbucket.org/StylingAndroid/palette/src/43265bd89cde041455531813d77551353a449812/?at=Part1).　调色板Palette非常易用，这部分代码是一个简单程序，从图片取出关键颜色，并显示在图片上．

调色板Palette是在Android L引入的，现已经打包进support design库，向后兼容回API 7．

看代码．布局上包含一个显示图片的ImageView和一个表格排列的View对象以显示调色版从图片取到的各种颜色：

按照Android惯例，在onCreate函数里从布局文件里取得各个View的引用，另外使用ActionBar的菜单项来打开图片．（喜欢使用注入的，可以考虑ButterKnife库，在声明时即绑定对各个View的引用，在onCreate里调用ButterKnife.bind(activity)来完成同样的工作）．

第一个要解释的点是在ActionBar上打开图片，直接调用系统的选文件功能．不是因为开发者犯懒（当安卓已经有丰富多彩的文件选择程序后，自己重新发明轮子毛意思），而是用户提供一致性，所有应用都使用一个标准的文件选取机制，对用户而言学习的成本要小很多．

另一个点是在异步任务加载图片．

我们用一个弱引用WeakReference保证Activity在他自己的自然生命周期结束时可以释放，不会导致上下文泄露（如用户退出Activity)．调色板加载的时间很短，不会真有什么问题，但对上下问泄露做保护总是值得做的，没什么好说的．

一旦位图加载完成，就可以从中取出调色板Palette信息，且听下回分解．

第二部分源码在[在此](https://bitbucket.org/StylingAndroid/palette/src/eba5e52ba2cbf0ce2611afeeba24834f7f2bfdef/?at=Part2)
上一章讲到调色板Palette库能让我们从位图中取出颜色信息，也完成了打开图片．本章来看怎么从图片取出颜色信息．

首先，在设置位图的函数里，创建调色板． Palette.generateAsync(bitmap, PaletteListener.newInstance(activity));

虽然可以在异步任务加载图片时调用调色板Palette的同步方法，我们在此选用看起来更直白的异步方法版本，　传入俩参数：位图对象已从它上面取色，和异步回调对象（实现了PaletteListener接口）

加载调色板的异步任务在onPostExecute()里调用回调的onGenerated()方法，这个方法检查activity还没释放回收时，调用setPalette()把调色板对象设置给activity.

现在需要在Activity里定义setPalette()方法.

首先要检查接收到的调色板是否有效（无效则隐藏覆盖在图上的View对象）．然后从图上解出几个颜色．调色板可以搞出若干中颜色，我们可以从中拿出满足特定标准的一个．调色板可获得的颜色有普通，亮色和暗色，分别又可以分为鲜艳的(Vibrant)和柔和的(Muted)．应用可以选择适合的用，例如，若我们要从图片取一个背景色来显示亮色的文本，可以选暗色系（鲜艳或柔和的暗色），这样亮色文本和它的背景的对比度才足够了．

调色板默认的尝试从图片提取１６种颜色后再从中选取．用额外的方法可以指定颜色数量．数量越大则精度更高，要花的时间也越长．理论上可以调用Palette#getPalette()取到所有发现的颜色列表，然并卵，满足特定标准的几类颜色远比一组没归类的列表有用得多．

调色板搞到的颜色用PaletteItem类对象表示，我们可以从这个对象取到ＲＧＢ或者ＨＳＬ颜色空间格式的颜色信息．

运行应用并加载一张图片就可以看到获得的这几个颜色（示例图片为沃特福特吉祥物Harry正帮助乌迪内斯球员Luis Muriel）

setSwatch()函数把颜色设置到布局里对应的View对象上，我们先检查PaletteItem非空，　这个很重要！不能保证这几种颜色都可以从任何一张图片取得到．

下章再选个图，分析调色版能为我们从中拿到的颜色信息．


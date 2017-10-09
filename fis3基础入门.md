FIS3 是面向前端的工程构建工具。解决前端工程中性能优化、资源加载（异步、同步、按需、预加载、依赖管理、合并、内嵌）、模块化开发、自动化工具、开发规范、代码部署等问题。

安装

首先需要先安装node和npm,详细步骤，见Mac安装node和npm。

确认安装node和npm之后，就可以安装fis3了，打开命令行操作：

nam install -g fis3

安装之后，可以通过 fis3 -v检测是否安装成功，安装成功会出现如下内容：



简单实例－发布项目

1.使用命令行工具进入该项目的根目录；
2.在根目录下有一个ifs-conf.js的配置文件，通常我们把该文件所在的目录约定为项目的根目录；
3.在根目录下运行命令：
     fis3 release -d ./output
构建发布到项目根目录下的output目录中，语法为 fis3  release -d <path>
<path>为任意路径
运行结果如下：


运行结束就可以在output文件夹中，看到发布的项目文件。

 ＝＝＝＝>



使用fis3构建项目一个重要的特性就是构建过程对资源中的URI进行了替换，替换成了绝对的URI。简单说就是相对路径换成了绝对路径，而这个是fis3的一个重要特性，资源定位。它可以有效的分离开发路径与部署路径之间的关系，工程师只需要使用相对路径来定位自己的开发资源即可，而不用担心线上运行时找不到它们，而且代码具有很强的一致性。

默认不配置的情况下只是将资源相对路径修改成绝对路径。通过配置文件可以分离开发路径／源码路径和部署路径。比如我们希望项目中所有的静态资源构建后到static目录下。

// 配置配置文件，注意，清空所有的配置，只留下以下代码即可。
fis.match('*.{png,js,css}', {release:'/static/$0'});

添加完上面的配置，再次运行发布命令。发布之后的项目结构变成了如下：

执行命令之后，改变了部署文件的路径，还可以给url添加文件指纹（时间戳或者md5戳）。

FIS3的构建是不会对源码做修改的，而是构建产出到另一个目录，并且构建到结果才是用来上线使用的。

配置文件

默认配置文件为 fis-conf.js，fis3编译的整个流程都是通过配置来控制的，如果配置文件为空，则是将文件中的相对路径替换成绝对路径。

fis.match()   //配置接口

fis.match(selector,props)
selector：是要匹配文件的路径，selector的设置可以影响到与该selector匹配到文件。
props：是编译规则属性，包括文件属性和插件属性。而且规则属性具有“覆盖特性”，即应用相同的规则属性，后面的应用会覆盖前面应用的。
例如：
fis.match('*.js',{ useHash:false});
//说明：匹配所有js文件，并将这些js文件的配置规则设置为useHash:false（是否添加时间戳）

fis.media()

能提供多种状态，这里的状态指的是配置环境，一种状态对应一种配置。例如，我们希望在某种状态下编译对应的配置，那么我们就可以使用该配置的状态名，在执行发布的时候，就执行这个状态下的配置。
例如：

fis.media(‘demo’).match(‘.js’,{'
     optimizer:fis.plugin(‘uglify-js')
});
然后执行fis命令：
fis release demo
我们就在状态demo下执行对js文件的压缩配置，也就是说，我们在fis－conf.js文件中，可以配置多种状态的执行操作，以不同的状态名标识，在执行fis命令时，通过状态名称就可以调用执行对应的操作。
默认情况下fis3是在开发环境这个状态下，名称为’dev’，即media（‘dev’）配置的。

命令： fis3 inspect
我们执行上面的命令来查看文件名中名中属性的情况。fis3 inspect是一个非常重要的命令，可以查看文件分配到的属性，这些属性决定了文件将被如何编译处理。

命令：fis3 inspect <media>
可以查看media的分配情况。

文件指纹

文件指纹，唯一标识一个文件。在开启强缓存的情况下，如果文件的 URL 不发生变化，无法刷新浏览器缓存。一般都需要通过一些手段来强刷缓存，一种方式是添加时间戳，每次上线更新文件，给这个资源文件的 URL 添加上时间戳。

<img src="a.png?t=12012121">

而 FIS3 选择的是添加 MD5 戳，直接修改文件的 URL，而不是在其后添加 query。
对 js、css、png 图片引用 URL 添加 md5 戳，配置如下；

//清除其他配置，只剩下如下配置
fis.match('*.{js,css,png}', { useHash: true });

构建程序

fis3 release -d ../output

构建之后文件变化

文件名称变化

文件引用变化


压缩资源
为了减少资源网络传输大小，通过压缩器对js,css,图片进行压缩是一直以来前端工程优化的选择。在fis3中通过在配置文件中，配置压缩器即可。

// 清除其他配置，只保留如下配置
fis.match('*.js', {
// fis-optimizer-uglify-js 插件进行压缩，已内置
optimizer: fis.plugin('uglify-js')
});

fis.match('*.css', {
// fis-optimizer-clean-css 插件进行压缩，已内置
optimizer: fis.plugin('clean-css')
});

fis.match('*.png', {
// fis-optimizer-png-compressor 插件进行压缩，已内置
optimizer: fis.plugin('png-compressor')
});

图片合并

压缩了静态资源，我们还可以对图片进行合并，来减少请求数量。
FIS3 提供了比较简易、使用方便的图片合并工具。通过配置即可调用此工具并对资源进行合并。
FIS3 构建会对 CSS 中，路径带 ?__sprite 的图片进行合并。为了节省编译的时间，分配到 useSprite: true 的 CSS 文件才会被处理。

css文件
li.list-1::before { background-image: url('./img/list-1.png?__sprite'); }
li.list-2::before{ background-image: url('./img/list-2.png?__sprite'); }

配置文件
// 启用 fis-spriter-csssprites 插件
fis.match('::package', {
spriter: fis.plugin('csssprites')
})
// 对 CSS 进行图片合并
fis.match('*.css', {
// 给匹配到的文件分配属性 `useSprite`，只有分配了该属性之后才会被处理
useSprite: true
});

处理结果

css文件也被处理


功能组合
用 FIS3 做压缩、文件指纹、图片合并、资源定位，现在把这些功能组合起来，配置文件如下：
// 加 md5
fis.match('*.{js,css,png}', { useHash: true });
// 启用 fis-spriter-csssprites 插件
fis.match('::package', { spriter: fis.plugin('csssprites') });
// 对 CSS 进行图片合并
fis.match('*.css', {
// 给匹配到的文件分配属性 `useSprite`
useSprite: true });
fis.match('*.js', {
// fis-optimizer-uglify-js 插件进行压缩，已内置
optimizer: fis.plugin('uglify-js') });
fis.match('*.css', {
// fis-optimizer-clean-css 插件进行压缩，已内置
optimizer: fis.plugin('clean-css') });
fis.match('*.png', {
// fis-optimizer-png-compressor 插件进行压缩，已内置
optimizer: fis.plugin('png-compressor') });






































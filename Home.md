#功能实现：videoplayer模块_部分播放自定义视图

##任务说明

根据项目整体要求，在不同页面上，有能对视频进行“部分”播放的需求，如下：

<img src="http://7xsct4.com1.z0.glb.clouddn.com/16-9-4/60873076.jpg" width = "30%"  />

> 以上页面包含三个部分：
>  
> 1 导航条部分
> 
> 2 视频播放部分
> 
> 3 评论列表部分

其中视频播放部分视图如下：

<img src="http://7xsct4.com1.z0.glb.clouddn.com/16-9-4/11437625.jpg" width = "50%"  />


##任务分析
通过需求、原型图及高保真模型图可以得知，我们最终要实现的是一个可以用来进行“部分”视频播放的功能；
为了**方便各不同页面对这种“部分”视频播放视图的运用**，我们将采用**自定义视图**的方式来完成功功能；

###视图方面：

- 一个播放/暂停按钮 
- 一个进度条  
- 一个全屏按钮  
- 一个SurfaceView (用来展示视频)  

###涉及主要技能
- MediaPlayer
- SurfaceView

###实现所需依赖
* 依赖vitamio的MediaPlayer进行视频播放
* 依赖SurfaceView来进行视频展示

###代码设计
采用自定义控件，使用MediaPlayer+SurfaceView，对视频播放进行功能实现

	public class SimpleVideoPlayer extends FrameLayout {}

对外提供三个方法，用来对MediaPlayer进行生命周期及状态控制

	void onResume(){} // 用来初始状态

	void onPause(){} // 用来释放状态

	void setVideoPath(){} // 对播放资源进行设置

> 相关说明：
> 
> onResume:在Acitivty的onResume内调用,与Activity状态保持同步,用来初始和准备MediaPlayer
> 
> onPause:在Activity的onPause内调用,与Activity状态保持同步,用来暂停和释放MediaPlayer
> 
> setVideoPath: 在onResume之前调用，用来设置视频播放所需资源

内部实现

	// 视图初始化，只在构造方法中调用一次
    private void init() {
        LayoutInflater.from(getContext()).inflate(R.layout.view_simple_video_player, this, true); // 初始当前视图内容
        initSurfaceView(); // 初始化SurfaceView
        initControllerViews(); // 初始化视频播放控制视图
    }

	// 与Activity状态保持同步
	public void onResume() {
        initMediaPlayer(); // 初始化MediaPlayer，设置一系列监听器
        prepareMediaPlayer(); // 准备MediaPlayer，同时更新UI状态
    }

	// 与Activity状态保持同步
    public void onPause() {
        pauseMediaPlayer(); // 暂停播放，同时更新UI状态
        releaseMediaPlayer(); // 释放MediaPlayer，同时更新UI状态
    }

##代码实施讲解
> 前置要求：
> 
> 1 已理解任务分析
> 
> 2 已掌握Vitamio导入及使用
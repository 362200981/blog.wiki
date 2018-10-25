### 1. launchMode
* **standard**:标准模式
* **singleTop**:栈顶复用模式
* **singleTask**:栈内复用模式。默认具有clearTop效果
* **singleInstance**:单实例模式。单独占用一个任务栈

### 2. Intent中制定flag标志位（注：优先级高于launchMode，当同时存在，优先使用flag）
* **FLAG_ACTIVITY_NO_HISTORY**\
不会加入到历史栈中，只要用户离开该activity，就会finish掉，并且重来不会调用onAcitivityForResult，在manifest中设置android:hoHistory效果一样

* **FLAG_ACTIVITY_SINGLE_TOP**\
同launchMode中的singleTop

* **FLAG_ACTIVITY_NEW_TASK**\
启动activity之前先检查有无栈，有栈则压栈，无栈就先创建栈，再启动activity，注意如果试图从非activity的非正常途径启动一个activity，比如从一个service中启动一个activity，则intent必须要添加FLAG_ACTIVITY_NEW_TASK标记

* **FLAG_ACTIVITY_MULTIPLE_TASK**
* **FLAG_ACTIVITY_CLEAR_TOP**\
同singleTask

* **FLAG_ACTIVITY_FORWARD_RESULT**\
同startActivityForResult

* **FLAG_ACTIVITY_PREVIOUS_IS_TOP**
* **FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS**
* **FLAG_ACTIVITY_BROUGHT_TO_FRONT**
* **FLAG_ACTIVITY_RESET_TASK_IF_NEEDED**
* **FLAG_ACTIVITY_LAUNCHED_FROM_HISTORY**
* **FLAG_ACTIVITY_CLEAR_WHEN_TASK_RESET**
* **FLAG_ACTIVITY_NEW_DOCUMENT**
* **FLAG_ACTIVITY_NO_USER_ACTION**
* **FLAG_ACTIVITY_REORDER_TO_FRONT**
* **FLAG_ACTIVITY_NO_ANIMATION**
* **FLAG_ACTIVITY_CLEAR_TASK**\
移除栈内所有，此activity将变成一个空栈中新的最底端的activity

* **FLAG_ACTIVITY_TASK_ON_HOME**
* **FLAG_ACTIVITY_RETAIN_IN_RECENTS**
* **FLAG_ACTIVITY_LAUNCH_ADJACENT**
* **FLAG_ACTIVITY_MATCH_EXTERNAL**


### 3.Activity的主要属性：（在 AndroidManifest.xml中 <activity  android:XXX  />）
* allowTaskReparenting：设置成true时，和Intent的FLAG_ACTIVITY_NEW_TASK标记类似。
* alwaysRetainTaskStat:   如果用户长时间将某个task移入后台，则系统会将该task的栈内容弹出只剩下栈底的activity，此时用户再返回，则只能看到根activity了。如果栈底的activity的这个属性设置成true，则将阻止这一行为，从而保留所有的栈内容。
* clearTaskOnLaunch：根activity的这个属性设置成true时，和上面的alwaysRetainTaskStat的属性为true情况搞好相反。
* finishOnTaskLaunch：对于任何activity，如果它的这个属性设置成true，则当task被放置到后台，然后重新启动后，该activity将不存在了。
* android:hoHistory：启动该activity将不被放入栈中，离开该页面就会finish掉，并且永远不会回调onActivityForResult


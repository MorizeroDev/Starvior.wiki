>持续测试中的算法,需调试
# RayCast扫描
+ 位于`Experiments/TRayMapBuilder.cs`
+ 需`using MyNamespace.tRayMapBuilder`
+ 携带有`RayMap`类用以保存扫描图
+ 在`Chara`中注册`inPosEvent`事件Listener(`_Shoot`)
+ 通过注册的事件读取`Chara`中`mPos`(MoveArrow的位置提示)的`position`(作为参数传入`_Shoot`)
+ 以`RayMap`类作为参数,以`inRayMapEvent`事件Invoke的形式输出至`TSearcher`类(TRayMapBuilder内被标记为`receiverSearcher`)

# 寻路脚本
+ 位于`Experiments/TSearcher.cs`
+ 需`using MyNamespace.tSearcher`
+ 携带有`StorageTree`及`StorageTreeNode`类(可索引树形结构)用以保存路径
+ 携带有`MyV2IPair`用以整合前后坐标值
+ 在自身注册 `inRayMapEvent`的Listener(`_BuildQueueWork`)
+ 通过注册的事件读取`TRayMapBuildr`中的`RayMap类`(作为参数传入`_BuildQueueWork`)
+ 以`MovementStatus`枚举作为参数,以`inMovementsEvent`事件Invoke的形式输出至`TMovementTranslator`类(TSearcher内被标记为`receiverSearcher`)

# 翻译脚本
>施工中

+ 位于`Experiments/TMovementTranslator.cs`
+ 需 `using MyNamespace.tMovementTranslator`
+ 携带有队列`Queue<MovementStatus> statusQueue`
+ 在自身注册`inMovementsEvent`的Listener(`EnqueueStatus`)用以接收作为参数传入的`MovementStatus`枚举压入队列`statusQueue`
+ 翻译队列
> 后续功能将传参至Chara.cs, 正在施工中
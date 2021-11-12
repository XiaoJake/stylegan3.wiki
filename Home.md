https://mp.weixin.qq.com/s?__biz=MzU4NTY4Mzg1Mw==&mid=2247514526&idx=1&sn=376a3684fb66ce90406f5f87cbf3afe5&chksm=fd843f7ccaf3b66af91df5fea7415c6dfed4a2fbc1e6205cafa6f044b49e4761bd13d400e603&mpshare=1&scene=1&srcid=1013fvemvwOREHUOTGt5QJkR&sharer_sharetime=1634118387064&sharer_shareid=040ce859203a3ad6dcf8281210787564&version=3.1.18.6007&platform=win#rd

我们知道，尽管生成式对抗网络具有层级卷积的性质，但由于过度依赖绝对像素坐标往往会出现图像细节“粘”在坐标上的现象，原因多出自”粗糙“的信号处理过程和神经网络混叠上。

在这项研究中，英伟达将网络中的所有信号解释为连续的，并对架构进行轻微调整保证不需要的信息不会泄漏到分层合成过程，最终得到了StyleGAN3，相比于StyleGAN2，它在保证了图像基本质量的同时，明显改善了其内部的表示方式——即使在亚像素尺度上也能实现绝对的平移和旋转。

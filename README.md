项目环境部署说明
本文档用于指导项目相关依赖库与代码仓库的部署流程，严格按照步骤执行即可完成环境配置。
一、项目基础路径
项目核心工作空间与代码根路径：
plaintext
/home/songfei/catkin_ws/src/open_vocabulary/open_vocabulary
二、依赖库安装
1. 安装 GroundingSAM2
进入 GroundingSAM2 项目目录
bash
运行
cd Grounded-SAM-2
执行本地安装命令
bash
运行
pip install -e .
2. 安装 Grounding DINO
执行以下命令完成安装（添加--no-build-isolation避免构建隔离问题）：
bash
运行
pip install -e grounding_dino --no-build-isolation
三、代码仓库下载
下载 GraspGen 代码到指定路径：
bash
运行
# 目标路径
/home/songfei/catkin_ws/src/piper_ros/src
在上述路径下完成 GraspGen 仓库的下载 / 克隆操作。
总结
项目基础目录固定为 /home/songfei/catkin_ws/src/open_vocabulary/open_vocabulary
依次安装 GroundingSAM2、Grounding DINO 两个核心依赖库
在 /home/songfei/catkin_ws/src/piper_ros/src 目录下载 GraspGen 代码

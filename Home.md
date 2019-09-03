Welcome to the infrared-and-visual-odometry wiki!
本项目使用红外及可见光图像，对二者进行融合，将融合后的图像进行提取特征，之后进行特征匹配操作，再使用2D——2D对极几何或3D——2D的PnP方法，算出本质矩阵E或基础矩阵F，使用这些矩阵来算得旋转矩阵R和位移矩阵t。最后实现视觉里程计操作。
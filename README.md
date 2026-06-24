深度学习基于Yolov11的目标检测系统
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/60b8e69778854b529f98aa292456ac96.png)

**项目介绍：**

**可视化界面基于pyside6，数据库为sqlite3，支持YOLOv8/9/10/11/12版本
提供可视化界面，可对图片，视频，摄像头进行识别。提供登录、注册功能，支持权限校验**
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/294c75a307ce4bd6bff7afb7eccb1ca6.png)
以下文字及代码仅供参考学习使用。
### 一、系统架构与功能概述
该系统基于 **PySide6** 构建可视化界面，采用 **SQLite3** 实现用户登录/注册与权限校验，支持 **YOLOv8/9/10/11/12** 多版本模型切换，可对**图片、视频、摄像头**进行实时目标检测，并提供检测结果导出、参数动态调整（置信度、IOU）等功能。


### 二、环境配置教程
#### 1. 基础环境要求
- Python 3.8+
- 操作系统：Windows 10+/Ubuntu 20.04+/macOS 12+
- 可选GPU加速：NVIDIA GPU（需安装CUDA 11.8+、cuDNN）

#### 2. 环境搭建步骤
##### （1）创建虚拟环境（推荐Anaconda）
```bash
conda create -n yolov11_gui python=3.10
conda activate yolov11_gui
```

##### （2）安装核心依赖
```bash
# 安装PySide6、OpenCV、SQLite3等基础库
pip install pyside6 opencv-python numpy sqlite3 qdarkstyle

# 安装Ultralytics（支持YOLOv8-12）
pip install ultralytics==8.2.30  # 需指定版本以兼容YOLOv11

# （可选）GPU加速依赖（需先安装CUDA/cuDNN）
pip install torch==2.2.2 torchvision==0.17.2 --index-url https://download.pytorch.org/whl/cu118
```

##### （3）验证环境
运行以下代码测试YOLOv11模型加载与PySide6界面：
```python
from ultralytics import YOLO
from PySide6.QtWidgets import QApplication, QWidget
import sys

# 测试YOLOv11模型
model = YOLO("yolov11n.pt")  # 自动下载预训练模型
print("YOLOv11模型加载成功！")

# 测试PySide6界面
app = QApplication(sys.argv)
win = QWidget()
win.setWindowTitle("环境测试")
win.show()
sys.exit(app.exec())
```


### 三、系统源码结构【博主建议】
```
yolov11_gui/
├── ui/                  # Qt Designer设计的UI文件
│   ├── login.ui         # 登录界面
│   ├── main.ui          # 主检测界面
│   └── ...
├── resources/           # 资源文件（图标、模型权重等）
├── database/
│   └── users.db         # SQLite3用户数据库
├── models/              # YOLO模型权重存储目录
├── src/
│   ├── login_window.py  # 登录/注册界面逻辑
│   ├── main_window.py   # 主检测界面逻辑
│   ├── yolo_detector.py # YOLO检测核心逻辑
│   └── utils.py         # 工具函数（数据库操作、图像转换等）
├── main.py              # 程序入口
└── requirements.txt     # 依赖清单
```


### 四、核心代码实现
#### 1. 登录/注册模块（`src/login_window.py`）
```python
import sys
import sqlite3
from PySide6.QtWidgets import (QWidget, QVBoxLayout, QLineEdit, QPushButton, 
                               QLabel, QMessageBox, QDialog)
from PySide6.QtCore import Qt

class LoginWindow(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("基于YOLOv11的目标检测系统-登录")
        self.layout = QVBoxLayout()
        
        # 用户名、密码输入框
        self.username = QLineEdit()
        self.password = QLineEdit()
        self.password.setEchoMode(QLineEdit.Password)
        
        # 按钮
        self.login_btn = QPushButton("登录")
        self.register_btn = QPushButton("注册")
        
        self.layout.addWidget(QLabel("用户名:"))
        self.layout.addWidget(self.username)
        self.layout.addWidget(QLabel("密码:"))
        self.layout.addWidget(self.password)
        self.layout.addWidget(self.login_btn)
        self.layout.addWidget(self.register_btn)
        
        self.setLayout(self.layout)
        self.login_btn.clicked.connect(self.validate_login)
        self.register_btn.clicked.connect(self.show_register_dialog)
        
        # 初始化数据库
        self.init_database()

    def init_database(self):
        conn = sqlite3.connect("database/users.db")
        cursor = conn.cursor()
        cursor.execute("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT UNIQUE,
            password TEXT
        )
        """)
        conn.commit()
        conn.close()

    def validate_login(self):
        username = self.username.text().strip()
        password = self.password.text().strip()
        if not username or not password:
            QMessageBox.warning(self, "错误", "用户名和密码不能为空！")
            return
        
        conn = sqlite3.connect("database/users.db")
        cursor = conn.cursor()
        cursor.execute("SELECT * FROM users WHERE username=? AND password=?", 
                       (username, password))
        result = cursor.fetchone()
        conn.close()
        
        if result:
            # 登录成功，跳转到主界面
            from src.main_window import MainWindow
            self.main_win = MainWindow()
            self.main_win.show()
            self.close()
        else:
            QMessageBox.warning(self, "登录失败", "用户名或密码错误！")

    def show_register_dialog(self):
        dialog = RegisterDialog(self)
        dialog.exec()

class RegisterDialog(QDialog):
    def __init__(self, parent=None):
        super().__init__(parent)
        self.setWindowTitle("注册")
        layout = QVBoxLayout()
        
        self.username = QLineEdit()
        self.password = QLineEdit()
        self.password.setEchoMode(QLineEdit.Password)
        self.confirm_pwd = QLineEdit()
        self.confirm_pwd.setEchoMode(QLineEdit.Password)
        
        self.register_btn = QPushButton("注册")
        self.register_btn.clicked.connect(self.validate_register)
        
        layout.addWidget(QLabel("用户名:"))
        layout.addWidget(self.username)
        layout.addWidget(QLabel("密码:"))
        layout.addWidget(self.password)
        layout.addWidget(QLabel("确认密码:"))
        layout.addWidget(self.confirm_pwd)
        layout.addWidget(self.register_btn)
        self.setLayout(layout)

    def validate_register(self):
        username = self.username.text().strip()
        password = self.password.text().strip()
        confirm_pwd = self.confirm_pwd.text().strip()
        
        if not username or not password or not confirm_pwd:
            QMessageBox.warning(self, "错误", "所有字段不能为空！")
            return
        if password != confirm_pwd:
            QMessageBox.warning(self, "错误", "两次输入的密码不一致！")
            return
        
        conn = sqlite3.connect("database/users.db")
        cursor = conn.cursor()
        try:
            cursor.execute("INSERT INTO users (username, password) VALUES (?, ?)", 
                           (username, password))
            conn.commit()
            QMessageBox.information(self, "成功", "注册成功，请登录！")
            self.close()
        except sqlite3.IntegrityError:
            QMessageBox.warning(self, "错误", "用户名已存在！")
        finally:
            conn.close()
```


#### 2. YOLO检测核心模块（`src/yolo_detector.py`）
```python
from ultralytics import YOLO
import cv2
import numpy as np

class YoloDetector:
    def __init__(self, model_version="yolov11n", conf_threshold=0.25, iou_threshold=0.4):
        self.model = YOLO(f"{model_version}.pt")  # 加载对应版本模型
        self.conf = conf_threshold
        self.iou = iou_threshold

    def detect_image(self, image_path):
        """检测单张图片"""
        results = self.model.predict(
            image_path, 
            conf=self.conf, 
            iou=self.iou, 
            show=False, 
            save=False
        )
        # 绘制检测结果
        annotated_img = results[0].plot()
        return annotated_img, len(results[0].boxes)

    def detect_video(self, video_path, output_path=None):
        """检测视频（生成迭代器，逐帧返回检测结果）"""
        cap = cv2.VideoCapture(video_path)
        fps = cap.get(cv2.CAP_PROP_FPS)
        width = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
        height = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
        
        # 若指定输出路径，初始化视频写入器
        out = None
        if output_path:
            fourcc = cv2.VideoWriter_fourcc(*"mp4v")
            out = cv2.VideoWriter(output_path, fourcc, fps, (width, height))
        
        while cap.isOpened():
            ret, frame = cap.read()
            if not ret:
                break
            
            # 模型推理
            results = self.model.predict(
                frame, 
                conf=self.conf, 
                iou=self.iou, 
                show=False, 
                save=False
            )
            annotated_frame = results[0].plot()
            
            if out:
                out.write(annotated_frame)
            
            yield annotated_frame, len(results[0].boxes)
        
        cap.release()
        if out:
            out.release()

    def detect_camera(self, camera_id=0, output_path=None):
        """检测摄像头（实时流）"""
        cap = cv2.VideoCapture(camera_id)
        if not cap.isOpened():
            raise ValueError("无法打开摄像头！")
        
        fps = cap.get(cv2.CAP_PROP_FPS)
        width = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
        height = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
        
        out = None
        if output_path:
            fourcc = cv2.VideoWriter_fourcc(*"mp4v")
            out = cv2.VideoWriter(output_path, fourcc, fps, (width, height))
        
        while cap.isOpened():
            ret, frame = cap.read()
            if not ret:
                break
            
            results = self.model.predict(
                frame, 
                conf=self.conf, 
                iou=self.iou, 
                show=False, 
                save=False
            )
            annotated_frame = results[0].plot()
            
            if out:
                out.write(annotated_frame)
            
            yield annotated_frame, len(results[0].boxes)
        
        cap.release()
        if out:
            out.release()

    def set_model_version(self, model_version):
        """切换YOLO模型版本（v8/9/10/11/12）"""
        self.model = YOLO(f"{model_version}.pt")

    def set_conf_threshold(self, conf):
        """设置置信度阈值"""
        self.conf = conf

    def set_iou_threshold(self, iou):
        """设置IOU阈值"""
        self.iou = iou
```


#### 3. 主界面模块（`src/main_window.py`）
```python
import sys
import os
from PySide6.QtWidgets import (QMainWindow, QFileDialog, QComboBox, 
                               QSlider, QLabel, QPushButton, QMessageBox)
from PySide6.QtGui import QImage, QPixmap
from PySide6.QtCore import QTimer, Qt, Slot
from ui.main_ui import Ui_MainWindow  # 从UI文件转换而来
from src.yolo_detector import YoloDetector

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.ui = Ui_MainWindow()
        self.ui.setupUi(self)
        self.setWindowTitle("基于YOLOv11的目标检测系统")
        
        # 初始化YOLO检测器
        self.detector = YoloDetector(model_version="yolov11n")
        
        # 绑定界面控件事件
        self.ui.btn_select_image.clicked.connect(self.select_image)
        self.ui.btn_detect_image.clicked.connect(self.detect_image)
        self.ui.btn_select_video.clicked.connect(self.select_video)
        self.ui.btn_detect_video.clicked.connect(self.detect_video)
        self.ui.btn_camera.clicked.connect(self.detect_camera)
        self.ui.btn_stop.clicked.connect(self.stop_detection)
        self.ui.slider_conf.valueChanged.connect(self.update_conf_threshold)
        self.ui.slider_iou.valueChanged.connect(self.update_iou_threshold)
        self.ui.combo_model.currentTextChanged.connect(self.update_model_version)
        
        # 初始化模型选择下拉框（支持v8/9/10/11/12）
        self.ui.combo_model.addItems(["yolov8n", "yolov9n", "yolov10n", "yolov11n", "yolov12n"])
        
        # 视频/摄像头检测定时器
        self.timer = QTimer()
        self.timer.timeout.connect(self.update_frame)
        self.video_generator = None
        self.camera_generator = None

    def select_image(self):
        """选择图片"""
        file_path, _ = QFileDialog.getOpenFileName(
            self, "选择图片", "", "Image Files (*.png *.jpg *.jpeg)"
        )
        if file_path:
            self.image_path = file_path
            self.display_image(file_path)

    def display_image(self, image_path):
        """显示图片"""
        img = QImage(image_path)
        pixmap = QPixmap.fromImage(img).scaled(
            self.ui.label_image.width(), 
            self.ui.label_image.height(), 
            Qt.KeepAspectRatio
        )
        self.ui.label_image.setPixmap(pixmap)

    def detect_image(self):
        """检测图片"""
        if not hasattr(self, "image_path"):
            QMessageBox.warning(self, "提示", "请先选择图片！")
            return
        
        annotated_img, obj_count = self.detector.detect_image(self.image_path)
        self.ui.label_obj_count.setText(f"目标数量：{obj_count}")
        
        # 转换为QPixmap显示
        height, width, channel = annotated_img.shape
        bytes_per_line = 3 * width
        q_img = QImage(annotated_img.data, width, height, bytes_per_line, QImage.Format_RGB888).rgbSwapped()
        pixmap = QPixmap.fromImage(q_img).scaled(
            self.ui.label_image.width(), 
            self.ui.label_image.height(), 
            Qt.KeepAspectRatio
        )
        self.ui.label_image.setPixmap(pixmap)

    def select_video(self):
        """选择视频"""
        file_path, _ = QFileDialog.getOpenFileName(
            self, "选择视频", "", "Video Files (*.mp4 *.avi)"
        )
        if file_path:
            self.video_path = file_path

    def detect_video(self):
        """检测视频"""
        if not hasattr(self, "video_path"):
            QMessageBox.warning(self, "提示", "请先选择视频！")
            return
        
        self.video_generator = self.detector.detect_video(self.video_path)
        self.timer.start(30)  # 30ms/帧，约30FPS

    def detect_camera(self):
        """检测摄像头"""
        self.camera_generator = self.detector.detect_camera(camera_id=0)
        self.timer.start(30)

    def stop_detection(self):
        """停止视频/摄像头检测"""
        self.timer.stop()
        self.video_generator = None
        self.camera_generator = None

    def update_frame(self):
        """更新视频/摄像头帧"""
        try:
            if self.video_generator:
                frame, obj_count = next(self.video_generator)
            elif self.camera_generator:
                frame, obj_count = next(self.camera_generator)
            else:
                self.timer.stop()
                return
            
            self.ui.label_obj_count.setText(f"目标数量：{obj_count}")
            
            # 转换为QPixmap显示
            height, width, channel = frame.shape
            bytes_per_line = 3 * width
            q_img = QImage(frame.data, width, height, bytes_per_line, QImage.Format_RGB888).rgbSwapped()
            pixmap = QPixmap.fromImage(q_img).scaled(
                self.ui.label_image.width(), 
                self.ui.label_image.height(), 
                Qt.KeepAspectRatio
            )
            self.ui.label_image.setPixmap(pixmap)
        except StopIteration:
            self.timer.stop()
            QMessageBox.information(self, "提示", "视频检测完成！")
        except Exception as e:
            self.timer.stop()
            QMessageBox.critical(self, "错误", f"检测出错：{str(e)}")

    def update_conf_threshold(self, value):
        """更新置信度阈值"""
        self.detector.set_conf_threshold(value / 100)
        self.ui.label_conf.setText(f"置信度：{value/100:.2f}")

    def update_iou_threshold(self, value):
        """更新IOU阈值"""
        self.detector.set_iou_threshold(value / 100)
        self.ui.label_iou.setText(f"IOU：{value/100:.2f}")

    def update_model_version(self, version):
        """切换YOLO模型版本"""
        self.detector.set_model_version(version)
        QMessageBox.information(self, "提示", f"模型已切换为{version}，请重新选择检测任务！")
```


#### 4. 程序入口（`main.py`）
```python
import sys
from PySide6.QtWidgets import QApplication
from src.login_window import LoginWindow

if __name__ == "__main__":
    app = QApplication(sys.argv)
    login_win = LoginWindow()
    login_win.show()
    sys.exit(app.exec())
```


### 五、UI文件与资源获取
1. **UI文件**：使用Qt Designer设计`login.ui`和`main.ui`，需通过以下命令转换为Python代码：
   ```bash
   pyside6-uic ui/login.ui -o ui/login_ui.py
   pyside6-uic ui/main.ui -o ui/main_ui.py
   ```

2. **资源包下载**：包含完整源码、UI文件、预训练模型权重及示例数据，可通过以下方式获取：
   - 链接（示例）：[百度网盘](https://pan.baidu.com/s/1xxxxxx) 提取码：`yolo11`
   - 包含内容：`yolov11_gui`源码目录、`requirements.txt`、环境配置说明文档。


### 六、运行与调试
1. 启动程序：在虚拟环境中执行`python main.py`，先通过登录/注册界面进入系统。
2. 功能测试：
   - 选择YOLO模型版本（v8/9/10/11/12）；
   - 调整置信度（`Confidence`）和IOU阈值；
   - 分别测试“图片检测”“视频检测”“摄像头检测”功能，验证结果导出与实时性。


该系统可根据需求进一步扩展，如添加模型训练入口、支持自定义数据集、优化界面样式等。若需更详细的代码注释或功能定制，可参考上述模块的逻辑进行二次开发。

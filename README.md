<div align="center">
  <h1>AI Samples - Hand Landmark Detection</h1>
  <img src="./resource/result.gif" alt="Hand detection result" style="zoom:80%;" />
</div>

## 👋 Overview

The `sample_hand_detection` sample application detects palms and hand landmarks from input images by using QNN for model inference.

It accepts an RGB image from the `image_publisher` node or the QRB ROS Camera. The application preprocesses the image, sends tensors to `qrb_ros_nn_inference`, postprocesses the palm and landmark results, and publishes the annotated image on `/handlandmark_result`.

<div align="center">
  <img src="./resource/arch.png" alt="sample_hand_detection architecture" />
</div>

| Node name | Function |
| --- | --- |
| `qrb_ros_camera` | Captures images from a Qualcomm camera and publishes ROS image topics. |
| `image_publisher` | Publishes a local image file to `/image_raw`. |
| `qrb_ros_hand_detector` | Preprocesses images, publishes inference tensors, postprocesses results, and publishes the annotated image. |
| `qrb_ros_nn_inference` | Loads the hand detection models, runs QNN inference, and publishes output tensors. |

## 🔎 Table of contents

- [Used ROS Topics](#-used-ros-topics)
- [Out-of-Box Usage](#-out-of-box-usage)
  - [Prerequisites](#prerequisites)
  - [Run on device](#run-on-device)
- [Visualization](#-visualization)
- [Build from source](#-build-from-source)
- [FAQs](#-faqs)
- [License](#-license)

## ⚓ Used ROS Topics

| ROS topic | Type | Description |
| --- | --- | --- |
| `/image_raw` | `<sensor_msgs/msg/Image>` | Input image published by `image_publisher` or `qrb_ros_camera`. |
| `/palm_detector_input_tensor` | `<qrb_ros_tensor_list_msgs/msg/TensorList>` | Preprocessed tensor sent to the palm detector. |
| `/palm_detector_output_tensor` | `<qrb_ros_tensor_list_msgs/msg/TensorList>` | Palm detector output tensor. |
| `/landmark_detector_input_tensor` | `<qrb_ros_tensor_list_msgs/msg/TensorList>` | Preprocessed tensor sent to the landmark detector. |
| `/landmark_detector_output_tensor` | `<qrb_ros_tensor_list_msgs/msg/TensorList>` | Landmark detector output tensor. |
| `/handlandmark_result` | `<sensor_msgs/msg/Image>` | Annotated hand landmark result image. |

## 🚀 Out-of-Box Usage

### Prerequisites

The Debian package installs the hand detection model files to `/opt/model/`. If the model files are missing, download `MediaPipeHandDetector.bin`, `MediaPipeHandLandmarkDetector.bin`, and `anchors_palm.npy` to `/opt/model/` before running the sample.

```bash
mkdir -p /opt/model && cd /opt/model
wget https://huggingface.co/qualcomm/MediaPipe-Hand-Detection/resolve/7c266a43cf0328c5e00c96007a339ae41ddffa65/MediaPipeHandDetector.bin?download=true -O MediaPipeHandDetector.bin
wget https://huggingface.co/qualcomm/MediaPipe-Hand-Detection/resolve/7c266a43cf0328c5e00c96007a339ae41ddffa65/MediaPipeHandLandmarkDetector.bin?download=true -O MediaPipeHandLandmarkDetector.bin
wget https://raw.githubusercontent.com/zmurez/MediaPipePyTorch/65f2549ba35cd61dfd29f402f6c21882a32fabb1/anchors_palm.npy -O anchors_palm.npy
```

Set up the NN inference runtime environment:

```bash
source /opt/ros/jazzy/setup.bash
export ADSP_LIBRARY_PATH="/usr/lib/rfsa/adsp;/usr/lib/rfsa/adsp/hexagon-v81"
export CDSP_LIBRARY_PATH="/vendor/dsp/cdsp0;/usr/lib/rfsa/adsp/hexagon-v81"
```

### Run on device

Run the sample with the default image:

```bash
ros2 launch sample_hand_detection launch_with_image_publisher.py model_path:=/opt/model/
```

Run the sample with a custom image:

```bash
ros2 launch sample_hand_detection launch_with_image_publisher.py \
  image_path:=/path/to/image.jpg model_path:=/opt/model/
```

Run the sample with the IQ10 camera:

```bash
ros2 launch sample_hand_detection launch_with_qrb_ros_camera_iq10.py model_path:=/opt/model/
```

## 👨‍💻 Visualization

Use rqt to view `/handlandmark_result`. For details about installing and using rqt, see the ROS 2 Jazzy rqt documentation.

## 👨‍💻 Build from source

Source code is located at `sources/quic-qrb-ros/qrb_ros_samples/sample_hand_detection/` in the downstream Ubuntu workspace.

Build the Debian package:

```bash
cd build-utils/ubuntu/
python3 build.py --gen-debians --package ros-jazzy-sample-hand-detection
```

The built Debian package is available in:

```text
<workspace>/debian_packages/oss/ros-jazzy-sample-hand-detection/
```

Copy the package to the target device and install it:

```bash
scp <workspace>/debian_packages/oss/ros-jazzy-sample-hand-detection/ros-jazzy-sample-hand-detection_*.deb <user>@<device-ip>:~
apt install ./ros-jazzy-sample-hand-detection_*.deb
```

Refer to [Out-of-Box Usage](#-out-of-box-usage) to run the sample.

## ❔ FAQs

The default image is `input_image.jpg`, installed to the package share directory and selected automatically when `image_path` is not specified.

## 📜 License

Project is licensed under the [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause.html) License. See [LICENSE](./LICENSE) for the full license text.

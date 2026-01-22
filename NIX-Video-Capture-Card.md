Plugable HDMI Video Capture Card, USB 3.0 or USB C, Record, Stream and Go Live with DSLR, 1080P 60FPS with HDMI Pass Through - Compatible with Windows, Mac OS, Linux, OBS Streaming

https://www.amazon.com/dp/B07JLCJF96?maas=maas_adg_7D42C894F89C463AD3824DB1248FEE9F_afap_abs


## Getting started:

1. Plug HDMI cable into NIX capture card HDMI OUT port, Plug other end of HDMI cable into laptop HDMI port.
2. Plug FPV receiver into NIX capture card HDMI IN port.
2. Identify video port corresponding to camera (/dev/video0, /dev/video1, ...) `ffplay -f v4l2 -framerate 60 -video_size 1280x720 /dev/videoX`



# Sample code
```
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2

class CameraPublisher(Node):
    def __init__(self):

        super().__init__('camera_publisher')
        self.publisher_ = self.create_publisher(Image, 'image_raw', 10)
        self.timer = self.create_timer(0.05, self.timer_callback)
        self.cap = cv2.VideoCapture(4)
        self.bridge = CvBridge()
        self.get_logger().info('Camera Publisher Started')

    def timer_callback(self):
        ret, frame = self.cap.read()
        if ret:
            msg = self.bridge.cv2_to_imgmsg(frame, encoding='bgr8')
            self.publisher_.publish(msg)
        else:
            self.get_logger().warn("Camera frame not read!")

    def destroy_node(self):
        self.cap.release()
        super().destroy_node()

def main(args=None):
    rclpy.init(args=args)
    node = CameraPublisher()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```
compute stick을 쓰다가 다른 보드에서 사용하던 compute stick을 사용하려면 udev_rules.sh를 다시 실행해줘야함.

[udev_rules.sh](https://github.com/system-software-lab/nrf20/blob/main/vino120/install_NCS_udev_rules.sh)

``echo "File '97-myriad-usbboot.rules' is missing. Please make sure you installed 'Inference Engine Runtime for Intel® Movidius™ VPU'."``

같은 openvino 2020.4로 한 쪽은 raspberry pi 2 model B, 다른 쪽은 raspberry pi 3 model B 사용하였는데 
pi 3 쪽은 libgflags-dev 가 없어도 실행이 되고 pi 2에서 가져온 모델은 libgflags-dev가 필요함(실행파일 말고 make 단계에서) 
(2020.4.0-359-21e092122f4-releases/2020/4)

openvino 버전 확인 
/opt/intel/openvino/inference_engine/version.txt

time skew ( source file -> touch *)

1. ``touch *``

2. ``find . -exec touch {} \;
make clean;``

1번과 2번의 차이가 무엇인지 모름.

mnist 예제는 object detection 예제처럼 format reader 파일을 사용하지 않아서 
기존에 cmake 명령이 모든 예제를 포함하는 것이어서 mnist만 하려면 따로 CMakelist를 만들어줘야 하는데

```
ie_add_sample(NAME mnist
	SOURCES "${CMAKE_CURRENT_SOURCE_DIR}/main.cpp")
```

한 줄만 추가함.

[CMake](https://github.com/system-software-lab/nrf20/blob/main/vino119/mnist/CMakeLists.txt)


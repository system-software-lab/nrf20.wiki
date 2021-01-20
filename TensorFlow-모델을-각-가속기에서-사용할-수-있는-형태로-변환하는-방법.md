![](https://github.com/pinguin-der-bellt/ssl-2020/blob/main/model.png?raw=true)
tensorflow 모델 만들기

- mnist 모델을 만드는 기본 예제를  사용하였다.
(https://github.com/tensorflow/models/tree/master/official)

- 기본 모델과 양자화 모델 2가지를 만드는데, 변환 방법에 따라 여러가지 가속기를 사용할 수 있다.

- summary 함수를 사용하면 layer 정보를 얻을 수 있다.

- 양자화 모델을 만들 때에는 기존의 train 데이터를 이용하면 된다. 
  (기본 모델을 만들 때와 다른 손실 함수를 사용하는 경우가 있는데, 같은  함수를 사용하였다.)

- 모델 형식은 (.pb)이고, 같은 openvino에 쓸 모델이더라도 기본 모델을 만들 때 체크포인트를 저장하면
   다른 변환 방법을 사용할 수 있다(openvino slim의 경우 특정 모델에 한정하여 간단한 모델 변환 방법을 지원한다).   

- 양자화 모델로 TPU, CPU를 위한 모델을 만들 수 있고, 기본 모델로 VPU,CPU를 위한 모델을 만들 수 있다.

- TPU는 fully quantized model을 필요로 하고, VPU는 post quantization을 했을 때 추가되는 fake-quantize layer를 
 지원하지 않아 양자화 모델을 사용할 수 없다.

- 양자화 하는 방법은 post quantization, quantization aware training 2가지가 있는데, 
   위 그림은 post quantization 방법을 사용하였다.

- VPU는 openvino에서 지원하는 post quantization을 이용할 수 있고, tensorflow 모델을 만들 때,
  quantization aware training을 이용하면 된다.

- 하지만 위 그림에서 tensorflow version2를 사용하여 tf2에선 QAT가 tf1만큼 안정적이지 않다고 하여 사용하지 않았다.
(experimental이라고 뜨긴 뜨는데 실제로 되는지 확인해보지 않았다.)

- 모델 크기는 양자화 모델이 6.66MB, 기본 모델이 6.38MB이다.
![](https://github.com/pinguin-der-bellt/ssl-2020/blob/main/mnist/tensorflow/model/quant_result%20(1).PNG?raw=true)
![](https://github.com/pinguin-der-bellt/ssl-2020/blob/main/mnist/tensorflow/model/quant_X_result%20(1).PNG?raw=true)
![](https://software.intel.com/content/dam/develop/external/us/en/images/post-training-optimization-tool-777783.png)


[출처] https://software.intel.com/content/www/ru/ru/develop/articles/openvino-relnotes-2020.html
https://docs.openvinotoolkit.org/latest/pot_README.html



- Post-Training Optimization은 train 데이터가 필요 없고, full precision model을 low precision model로 바꿔준다.
 ( accuracy drop, train 데이터를 사용하고 "Provides hardware-specific configs" ???)
https://github.com/avbelova/POT_tutorial/blob/master/basic_materials/SampLeNet_FP32.json
https://docs.openvinotoolkit.org/latest/omz_tools_accuracy_checker_accuracy_checker_launcher_dlsdk_launcher_readme.html
"device - specifies which device will be used for infer. Supported: CPU, GPU, FPGA, MYRIAD, HDDL, Heterogeneous plugin as HETERO:target_device,fallback_device and Multi device plugin as"
POT에 .json file로 hardware configs를 넣어준다. -> hardware configs: MYRIAD(VPU)
https://docs.openvinotoolkit.org/latest/openvino_docs_IE_DG_supported_plugins_MYRIAD.html

예시:
launchers:
  - framework: dlsdk
    device: HETERO:FPGA,CPU
    caffe_model: path_to_model/alexnet.prototxt
    caffe_weights: path_to_weights/alexnet.caffemodel
    adapter: classification
    mo_params:
      batch: 4
    mo_flags:
      - reverse_input_channels
    cpu_extensions: custom_cpu_extensions.so

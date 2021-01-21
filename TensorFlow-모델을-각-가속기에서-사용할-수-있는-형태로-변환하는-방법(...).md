![](https://github.com/pinguin-der-bellt/ssl-2020/blob/main/model.png?raw=true)
## tensorflow 모델 만들기

- mnist 모델을 만드는 기본 예제를  사용하였다.
(https://github.com/tensorflow/models/tree/master/official)

- 기본 모델과 양자화 모델 2가지를 만드는데, 변환 방법에 따라 여러가지 가속기를 사용할 수 있다.

- summary 함수를 사용하면 layer 정보를 얻을 수 있다.
[model_summary1](https://github.com/pinguin-der-bellt/ssl-2020/blob/main/mnist/tensorflow/model/quant_result%20(1).PNG?raw=true) ,
[model_summary2](https://github.com/pinguin-der-bellt/ssl-2020/blob/main/mnist/tensorflow/model/quant_X_result%20(1).PNG?raw=true)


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

## CPU에서 사용할 모델 만들기

- tflite converter에 기본 모델이나 양자화 모델을 넣으면 끝이다. converter에 아무 옵션을 주지 않아도 변환이 가능하다.

- raspberry pi에서 사용할 모델을 C array로 바꾸지 않아도 된다. raspberry pi말고 다른 microcontroller에서 쓸 때는 C array를 쓰는 지 모르겠다.

- 양자화 모델로 만든 모델 크기는 1.57MB, 기본 모델로 만든 모델 크기는 6.27MB이다.

## VPU에서 사용할 모델 만들기

- model optimizer를 사용해야하는데 라즈베리파이에서 사용할 수는 없고, openvino toolkit을 PC에 설치해 사용했다.

![](https://github.com/pinguin-der-bellt/ssl-2020/blob/main/pre.PNG?raw=true)

- tensorflow version 1, version 2 등 변환할 프레임 워크에 따라 필요한 것을 설치하고 mo_tf를 이용할 수 있다.

- tensorflow 에서 Non 값으로 -1을 사용한 것을 그대로 input dim에 넣으면 안 되고 대신 1을 넣어줘야 한다.

``
Python .\mo_tf.py --saved_model_dir C:\Users\user\Document\saved_model_quant --input_shape [1,28,28,1]
``

![](https://github.com/system-software-lab/nrf20/blob/main/convert/openvino_model_convert.PNG?raw=true)

## TPU에서 사용할 모델 만들기

- tflite converter에서 option DEFAULT를 반드시 줘야 한다.

``converter.optimizations = [tf.lite.Optimize.DEFAULT]
``

![](https://github.com/system-software-lab/nrf20/blob/main/convert/edge_tpu_model.PNG?raw=true)
- Linux에서 edgetpu compiler를 설치하여 .tflite 파일을 compile 하면 _edgetpu가 붙은 모델이 나온다. 

- .log 파일에 지원이 안 되는 layer가 나온다.

- https://www.tensorflow.org/lite/guide/ops_compatibility
- https://www.tensorflow.org/lite/guide/faq#why_are_some_operations_not_implemented_in_tensorflow_lite

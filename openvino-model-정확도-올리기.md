![](https://software.intel.com/content/dam/develop/external/us/en/images/post-training-optimization-tool-777783.png)


[출처] https://software.intel.com/content/www/ru/ru/develop/articles/openvino-relnotes-2020.html
https://docs.openvinotoolkit.org/latest/pot_README.html



- Post-Training Optimization은 train 데이터가 필요 없고, full precision model을 low precision model로 바꿔준다.
 ( accuracy drop 가능)
- train 데이터를 사용하고 "Provides hardware-specific configs"를 넣어주면 정확도 향상에 도움이 되는가? 모름.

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
# 智能计算系统实验三：基于PyTorch的VGG19图像分类

## 实验目的

掌握PyTorch编程框架的使用，在CPU和DLP平台上实现基于VGG19网络的图像分类。

## 实验环境

- 硬件环境：CPU、DLP
- 软件环境：Torch 1.6.0、CNNL高性能算子库、CNRT运行时库、Python 3.7.4

## 文件说明

- `generate_pth.py` - 生成.pth权重文件
- `evaluate_cpu.py` - CPU平台推理
- `evaluate_cnnl_mfus.py` - DLP平台推理

## 运行方法

### 生成权重文件
```bash
python generate_pth.py
```

### CPU推理
```bash
python evaluate_cpu.py
```

### DLP推理
```bash
python evaluate_cnnl_mfus.py
```

## 评分标准

- 60分：正确生成.pth文件
- 80分：CPU上正确推理，得到正确分类结果
- 100分：DLP上正确推理，处理时间相比CPU有明显提升

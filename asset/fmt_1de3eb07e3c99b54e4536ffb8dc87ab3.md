
`except Exception as e:` 捕获异常后，打印 `f"Failed to load model from {path}: {e}"` 错误信息。

如果 `self.models` 为空，则抛出 `RuntimeError("No models could be loaded")`。

在 `predict(self, input_data)` 方法中，初始化 `results` 列表和 `failed_models` 计数器。对于每个模型，使用 `concurrent.futures.ThreadPoolExecutor` 设置预测超时，通过 `executor.submit(model.predict, input_data)` 提交任务，并调用 `future.result(timeout=self.timeout)` 获取结果。若发生 `concurrent.futures.TimeoutError` 或 `Exception`，则递增 `failed_models` 并打印错误信息。如果所有模型均失败，则抛出 `RuntimeError("All models failed to predict")`。最后，使用 `np.mean(results, axis=0)` 返回成功模型的平均预测结果。

```
except Exception as e:
    print(f"Failed to load model from {path}: {e}")

if not self.models:
    raise RuntimeError("No models could be loaded")

def predict(self, input_data):
    results = []
    failed_models = 0

    # Try prediction with each model
    for model in self.models:
        try:
            # Set a timeout for prediction
            with concurrent.futures.ThreadPoolExecutor() as executor:
                future = executor.submit(model.predict, input_data)
                prediction = future.result(timeout=self.timeout)
                results.append(prediction)
        except (concurrent.futures.TimeoutError, Exception) as e:
            failed_models += 1
            print(f"Model prediction failed: {e}")
            continue

    # If all models failed, raise exception
    if failed_models == len(self.models):
        raise RuntimeError("All models failed to predict")

    # Return average prediction from successful models
    return np.mean(results, axis=0)
```

系统监控和告警是任何实时物理应用的核心组件。它们提供系统性能的可视化，并在问题出现时触发干预措施。

```python
#### Real-time monitoring system for physics applications

class PhysicsModelMonitor:
    def __init__(self, model, expected_latency_ms=50,
                 alert_threshold=0.2):
        self.model = model
        self.expected_latency = expected_latency_ms
        self.alert_threshold = alert_threshold
        self.inference_times = []
        self.prediction_history = []
        self.alert_callbacks = []

    def register_alert_callback(self, callback):
        self.alert_callbacks.append(callback)

    def track_prediction(self, input_data):
        # Measure inference time
        start_time = time.time()
        prediction = self.model.predict(input_data)
        end_time = time.time()

        # Calculate metrics
        latency_ms = (end_time - start_time) * 1000
        self.inference_times.append(latency_ms)
        self.prediction_history.append(np.argmax(prediction[0]))

        # Keep only recent history
        if len(self.inference_times) > 1000:
            self.inference_times.pop(0)
            self.prediction_history.pop(0)

        # Check for anomalies
        self._check_latency_anomaly(latency_ms)
        self._check_prediction_distribution()

        return prediction

    def _check_latency_anomaly(self, current_latency):
        if len(self.inference_times) < 10:
            return

        # Alert if latency exceeds threshold
        avg_latency = np.mean(self.inference_times[-10:])
        if current_latency > avg_latency * (1 + self.alert_threshold):
            self._send_alert(f"Latency spike detected: {current_latency:.2f}ms vs avg {avg_latency:.2f}ms")

    def _check_prediction_distribution(self):
        if len(self.prediction_history) < 100:
            return

        # Check for unusual distribution in recent predictions
        recent = self.prediction_history[-50:]
        historical = self.prediction_history[-100:-50]

        # Calculate distribution shift
        recent_counts = np.bincount(recent)
        historical_counts = np.bincount(historical)

        # Ensure same shape by padding with zeros
        max_idx = max(len(recent_counts), len(historical_counts))
        recent_counts = np.pad(recent_counts, (0, max_idx - len(recent_counts)))
        historical_counts = np.pad(historical_counts, (0, max_idx - len(historical_counts)))

        # Convert to percentages
        recent_dist = recent_counts / np.sum(recent_counts)
        historical_dist = historical_counts / np.sum(historical_counts)

        # Calculate distribution difference
        dist_change = np.sum(np.abs(recent_dist - historical_dist))
        if dist_change > self.alert_threshold:
            self._send_alert(f"Prediction distribution shift detected: {dist_change:.2f}")

    def _send_alert(self, message):
        for callback in self.alert_callbacks:
            callback(message)
```

性能保证通常需要内置于物理应用中，特别是当应用与实验设备集成时。这些保证确保系统在指定参数范围内运行。

可扩展性考量必须适应物理研究中不断增长的数据量。今天设计的系统未来可能需要处理高出数个数量级的数据。

与现有物理基础设施的集成需要周密规划。许多研究设施在专用设备和数据采集系统上已有大量投入。

```python
#### Integration with physics DAQ (Data Acquisition) system

class PhysicsDAQIntegration:
    def __init__(self, model, input_adapter, output_handler,
                 sampling_rate_hz=100):
        self.model = model
        self.input_adapter = input_adapter  # Converts DAQ data to model input
        self.output_handler = output_handler  # Processes model output
        self.sampling_interval = 1.0 / sampling_rate_hz
        self.running = False
        self.thread = None

    def start(self):
        if self.running:
            return

        self.running = True
        self.thread = threading.Thread(target=self._processing_loop)
        self.thread.daemon = True
        self.thread.start()

    def stop(self):
        self.running = False
        if self.thread:
            self.thread.join(timeout=2.0)

    def _processing_loop(self):
        last_time = time.time()
        while self.running:
            current_time = time.time()
            elapsed = current_time - last_time

            if elapsed >= self.sampling_interval:
                # Get data from DAQ system
                raw_data = self.input_adapter.get_current_data()

                # Process with model
                model_input = self.input_adapter.preprocess(raw_data)
                prediction = self.model.predict(model_input)

                # Handle output (could trigger events, log results, etc.)
                self.output_handler.process(prediction, raw_data)

                # Update timing
                last_time = current_time
```

实时质量保证是物理应用的最后一个关键组成部分。它确保深度学习系统即使在具有挑战性的条件下也能持续产生科学有效的结果。

随着物理研究越来越多地融入实时处理，深度学习技术与实验科学的协同作用为科学发现创造了新的可能性。能够实时分析复杂现象，而非事后分析，正在改变研究人员设计实验和解释结果的方式。通过解决低延迟推理、流数据处理以及与专用仪器集成等独特挑战，人工智能系统正成为物理学家工具箱中不可或缺的工具，使得以前因计算限制而无法进行的研究成为可能。

### 物理仪器的边缘计算

边缘计算将深度学习的计算能力直接带到物理仪器上，无需依赖云服务或集中式数据中心即可实现实时分析。这种范式转变使得处理可以在数据产生的地方进行，显著降低了延迟，同时支持在远程或具有挑战性的环境中自主运行。对于物理研究而言，这意味着仪器可以独立做出智能决策，从信号中过滤噪声，并仅传输相关发现——这对于在偏远地区进行的实验或产生海量数据的实验至关重要。边缘计算还解决了带宽限制和隐私问题，同时优化了功耗，使其成为资源严重受限的长期实验或空间仪器的理想选择。

物理仪器的边缘部署始于理解目标环境的约束。与数据中心部署不同，边缘设备通常在有限的计算资源、内存和功耗下运行。现场仪器可能需要在恶劣条件下（如粒子加速器、远程天文台或空间平台）长时间自主运行。这一根本性约束重塑了我们进行模型设计和部署的方式。

资源约束要求根据特定研究需求仔细选择硬件。对于许多物理应用，专用硬件加速器提供了必要的计算效率。现场可编程门阵列（FPGA）为特定算法提供了出色的性能，且功耗相对较低。例如，基于FPGA的系统可能处理粒子物理实验中的探测器信号，直接在硬件中实现模式识别算法。

```python
#### Example of model quantization for edge deployment

import tensorflow as tf

##### Original floating-point model
original_model = tf.keras.models.load_model('physics_detector_model.h5')

##### Define quantization-aware training
quantized_model = tf.keras.Sequential([
    tf.keras.layers.experimental.preprocessing.Rescaling(1./255),
    tf.quantization.quantize_and_dequantize_v2(
        original_model, input_min=0, input_max=1,
        signed_input=False)
])

##### Convert to TensorFlow Lite format optimized for edge
converter = tf.lite.TFLiteConverter.from_keras_model(quantized_model)
converter.optimizations = [tf.lite.Optimize.DEFAULT]
tflite_model = converter.convert()

##### Save the compressed model
with open('edge_physics_model.tflite', 'wb') as f:
    f.write(tflite_model)
```

这个量化过程将模型精度从32位浮点数降低到8位整数，在保持许多物理应用可接受精度的同时，显著降低了内存需求和计算要求。对于分析探测器数据的典型卷积神经网络，这可以将模型大小减少75%，而精度损失极小。

当功耗约束允许时，图形处理单元（GPU）在边缘计算中仍然很有价值。NVIDIA的Jetson平台，特别是功耗高效的Jetson Nano或Xavier NX，在紧凑的外形中提供了强大的GPU计算能力。这些系统在光学仪器（如望远镜或显微镜）至关重要的计算机视觉任务中表现出色。

专用集成电路（ASIC），如Google的Edge TPU或Intel的Movidius神经计算棒，提供了具有极低功耗的专用神经网络加速。这些设备每瓦特可以执行数百万次推理，使其成为电池供电仪器的理想选择。

您是否考虑过硬件选择如何影响您的模型设计决策？计算架构通常需要特定的优化方法。

功耗优化是边缘部署的一个关键考虑因素，特别是对于远程或电池供电的物理仪器。策略性方法包括占空比循环，即系统在主动处理和低功耗睡眠模式之间交替。实施高效的电源管理需要仔细的硬件控制和智能调度。

```python
#### Example of duty cycling for power optimization

import time
import RPi.GPIO as GPIO
```

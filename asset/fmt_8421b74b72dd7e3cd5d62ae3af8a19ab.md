
### 音频记录逻辑

对于记录部分，我们将使用来自 UIKit 的广为人知的 `AVFoundation` 库，它完全符合我们的目的。

三个主要功能将实现核心逻辑：

#### 1. `recordAudio()`

使用 `AVAudioRecorder` 共享实例处理与语音录制相关的所有逻辑，并设置内部目录路径以保存生成的音频文件。

```py
@objc
func recordAudio(){
   recordingButton.isEnabled = false
   recordingLabel.isHidden = false
   stopRecordingButton.isEnabled = true

   // Code for audio record:
   let dirPath = NSSearchPathForDirectoriesInDomains(.documentDirectory, .userDomainMask, true)[0] as String
   let recordedFileName = "recording.wav"
   let pathArray = [dirPath, recordedFileName]
   let filePath = URL(string: pathArray.joined(separator: "/"))

   let recordingSession = AVAudioSession.sharedInstance()
   try! recordingSession.setCategory(AVAudioSession.Category.playAndRecord, options: .defaultToSpeaker)

   try! audioRecorder = AVAudioRecorder(url: filePath!, settings:  [:])
   audioRecorder.delegate = self
   audioRecorder.isMeteringEnabled = true
   audioRecorder.prepareToRecord()
   audioRecorder.record()

}
```

#### 2. `stopRecording()`

完成录音会话并使默认 iPhone 扬声器静音，以避免原始录音上出现任何不必要的噪音。

```py
@objc
func stopRecording() {
   stopRecordingButton.isEnabled = false
   recordingButton.isEnabled = true

   // Stop the recording and AVAudioRecord session previously active:
   audioRecorder.stop()
   let audioSession = AVAudioSession.sharedInstance()
   try! audioSession.setActive(false)
}

```

#### 3. `audioRecorderDidFinishRecording()` 委托

当 `AVAudioRecorder` 会话成功结束且未引发任何硬件相关错误时触发。它将记录器文件的路径发送给 `ASRViewController`。

```py
func audioRecorderDidFinishRecording(_ recorder: AVAudioRecorder, successfully flag: Bool) {
   if flag {
       asrController.recorderAudioURL = audioRecorder.url
       self.navigationController?.pushViewController(asrController, animated: true)
   }
   else {
       print("Your audio was not saved")
   }
}
```

### `ASRViewController`，处理 API 回调

API 期望一个 `[String: String]` 类型的字典——键是 `"audio"`，值是音频文件路径，实际上是一个字符串。

我们将使用 [Alamofire](https://web.archive.org/web/20221206024929/https://github.com/Alamofire/Alamofire) ，这是一个广泛使用的 Swift 软件包，用于处理与 Swift 的优雅的 HTTP 联网。用你喜欢的方法安装软件包，我用的是 `CocoaPod`。

*   创建将用于发送要编码到 `URLRequest` 中的 `POST` 请求值的参数；
*   使用 `Alamofire` 请求方法执行请求。传递 API 入口点、方法类型（在我们的例子中是 `POST`）和参数；
*   处理 API 响应结果。如果成功，我们将把 API 响应解析为 `JSON` 对象，并提取输出文本来显示它。

```py
func transcribeAudio() {
   let audioFilePath = audioRecorder.url! as String

   AF.request(URL.init(string: self.apiEntryPoint)!, method: .post, parameters: parameters, encoding: JSONEncoding.default, headers: .none).responseJSON { (response) in

   switch response.result {
       case .success(let value):
               if let JSON = value as? [String: Any] {
                   let trasncribedText = JSON["Output"] as! String
               }
           break
       case .failure(let error):
           print(error)
           break
       }
   }
}
```

### 结果

对于下面的音频文件：[Sample ASR](https://web.archive.org/web/20221206024929/https://soundcloud.com/user-77268239/sample-for-asr) ，我们从 API 调用：

![](img/f79b940f3f6daa7c97232c786ebcd14f.png) 获得结果 `JSON` 响应

## 结论

好的，这是整个项目的概述。从构建后端 API 来服务于我们的深度学习模型，到以有趣而简单的方式消费服务的小应用程序。我强烈建议您查看 `Github` repos 以获得更深入的见解：

正如你所看到的，语音合成和语音识别是非常有前途的，它们将不断改进，直到我们达到令人惊叹的结果。

对话式人工智能越来越接近无缝地讨论智能系统，甚至没有注意到与人类语音的任何实质性差异。

如果您想深入了解，我将为您提供更多资源：

感谢阅读！

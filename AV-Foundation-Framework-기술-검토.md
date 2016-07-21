# Custom video camera setting and preview with AVFoundation <br><br>

# Session  
세션은 AVFoundation Framework의 가장 베이스가 되는 개념으로, 세션은 input에서 output으로의 데이터 흐름을 관리하는 역할을 한다. <br><br>
```AVCaptureSession *session = [[AVCaptureSession alloc] init];``` <br><br>
와 같은 방법으로 간단히 선언할 수 있다.<br><br>

# Capture Device  
Capture Session을 선언한 다음에는 사용할 Capture Device를 선언해야한다. <br>
타입에 따라  <br><br>
```AVCaptureDevice *inputDevice = [AVCaptureDevice defaultDeviceWithMediaType:AVMediaTypeVideo];``` <br><br>
또는 <br><br>
```AVCaptureDevice *inputDevice = [AVCaptureDevice defaultDeviceWithMediaType:AVMediaTypeAudio];```<br><br>
와 같은 방식으로 생성할 수있다. <br><br>

# Capture Device Input 
그 다음으로는 Capture Device로 부터 생성되는 input을 Session에 등록하는 작업이 필요하다. <br>
```
AVCaptureDeviceInput *deviceInput = [AVCaptureDeviceInput deviceInputWithDevice:inputDevice error:&error];
if ( [session canAddInput:deviceInput] ) {
    [session addInput:deviceInput];
}
```
<br>

# Preview   
device의 output을 생성하기 전에, 카메라 버퍼에 있는 데이터를 미리 보고싶을 때, preview를 사용 할 수 있다.  <br><br>
```AVCaptureVideoPreviewLayer *previewLayer = [[AVCaptureVideoPreviewLayer alloc] initWithSession:session];```<br><br>
이와 같은 방식으로 device input으로 부터 흘러 들어오는 데이터를 관리하는 세션과 함께 초기해줌으로써 preview 객체를 생성하여 사용할 수 있다.<br><br>

# Start Running
```[session startRunning];``` <br><br> 
을 이용해  데이터 흐름을 관리하는 session객체의 메소드를 호출하면 내가 구현하고 싶었던 카메라 preview기능을 완성할 수 있다.<br><br>

# Capture Output  
input 디바이스로부터 생성된 데이터의 output 객체이다. output역시 session에 등록을 해주어 input에서 생성된 데이터가 들어갈 수 있도록 해주어야한다. <br>
```
AVCaptureVideoDataOutput *dataOutput = [AVCaptureVideoDataOutput new]; 
if ( [captureSession canAddOutput:dataOutput] {
    [captureSession addOutput:dataOutput];
}
```

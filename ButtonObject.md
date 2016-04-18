# ButtonObject 클래스
Starling의 Button클래스의 내용을 보고 저한테 필요한 기능만 넣어서 만든 클래스입니다.  
기본적으로 Button클래스를 보고 만들어서 Button클래스와 유사합니다.
ButtonObject는 하나의 텍스쳐만을 가지고오며, 버튼이 눌러졌을 때는 오직 크기변경만으로 눌려지는 모션을 표현합니다.    
  
## 변수
DownStateScale = 버튼이 눌러졌을 때 작아지는 정도를 나타내는 상수  
_buttonTexture = 버튼의 텍스쳐  
_state = 버튼의 현재상태  
_currentImage = 버튼의 현재 이미지  
_contents = 버튼의 이미지를 담은 Sprite  
_useHanCursor = 사용자의 터치에 대해 판별할 때 사용할 변수  
_enabled = 버튼의 사용가능상태를 판별하는 변수  
_triggerBounds = 사용자의 터치에 대해 위치를 판별할 때 사용할 변수
# CustomizeEvent 클래스
제작하면서 필요한 이벤트종류들을 따로 정의해서 모아둔 클래스입니다.  
모두 간단한 String변수이며 dispatch할때 문자열로 작성할까 생각했지만  
이런식으로 작성하는게 후에 수정하거나 다른상황이 생긴다는걸 고려했을 때 더 좋을 것같아 따로 작성하여 모아두었습니다.  
사용법은 Event클래스와 유사합니다.  
  
## 변수
PngLoadFail = Png파일의 로드를 실패했을 때 발생합니다.  
XmlLoadFail = Xml파일의 로드를 실패했을 때 발생합니다.  
AnimationStart = 애니메이션 시작버튼을 눌렀을 때 발생합니다.  
AnimationStop = 애니메이션이 멈춰야하는 상황일 때 발생합니다.  
SpriteDelete = Delete버튼을 눌렀을 때 발생합니다.  
ImageChange = ImageMode에서 이미지가 변경되었을 때 발생합니다.  
CompleteSave = 이미지저장이 완료되었을 때 발생합니다.  
ImageAdd = 이미지추가와 관련된 행동이 끝날 때 발생합니다.  
CompletePack = 새로운 SpriteSheet의 패킹이 완료되었을 때 발생합니다.  
ListChange = DropdownBar에서 현재선택하고있는 리스트가 변경되었을 때 발생합니다.  
ModeChange = RadioButtonManager의 key값이 변경되었을 때 발생합니다.  

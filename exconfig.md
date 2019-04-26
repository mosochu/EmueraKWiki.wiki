# 컨피그 설정의 강제 
Emuera는 csv 폴더 안에 "_fixed.config" 또는 "_default.config"라는 이름의 파일이 있으면 그 파일을 읽습니다.  
각 config파일의 서식은 emuera.config와 같습니다.
각 항목의 의미는[[컨피그|config]]의 항목을 참조해 주세요.

각 파일의 우선 순위는 Emuera가 config 파일을 읽는 순서를 따라갑니다.  
Emuera가 컨피그 파일을 읽는 순서는

	1. csv\_default.config
	2. emuera.config
	3. csv\_fixed.config

의 순서로, 나중에 읽힌 설정에 의해 덮어쓰기 됩니다.  
	_default.config의 설정은 emuera.config에 의해 덮어씌워지며, emuera.config의 설정은_fixed.config에 의해 덮어씌워집니다.  
또한 이러한 파일은 위의 경로, 파일명으로 존재하지 않으면 읽혀지지 않습니다.  
	csv폴더 안에 폴더를 만들어 그 아래에_fixed.config나_default.config를 두거나, default.config처럼 언더바가 빠진 파일명으로 만들면 읽히지 않습니다.

## _fixed.config
"_fixed.config"에 설정된 옵션은 "emuera.config"보다 우선됩니다.  
그러므로 "_fixed.config"로 지정된 항목은 Emuera의 설정창으로 변경할 수 없게 됩니다.  
"_fixed.config"는 의도한 동작을 하기 위해 특정 옵션이 필수인 경우에만 사용하십시오.  
예를 들어 Emuera의 줄바꿈 위치에 의존하는 스크립트에서는 "버튼 중간에 행을 반복하지 않음" 옵션을 YES로 할 필요가 있습니다.  
_Replace.csv, _Rename.csv를 이용할 필요가 있으면 이에 관한 옵션이 필수입니다.  
그 밖에 SETCOLOR을 이용한다면 배경색·문자색 등을 고정할 필요가 있습니다.  
그러나, 필수가 아닌 옵션까지 "_fixed.config"로 설정하면 유저 커스터마이즈가 불가능합니다.  
"_fixed.config"로 설정하는 항목은 최소한으로 해 주세요.

## _default.config
강제할 정도는 아니지만 추천하는 옵션이 있는 경우는 fixed대신 "_default.config"를 사용합니다.  
"_default.config"는 "emuera.config"가 존재하지 않을 경우 초기설정으로 사용됩니다.  
"emuera.config"가 존재하는 경우에는 "emuera.config"에서 설정한 옵션이 우선되므로 사용자가 설정한 옵션을 덮어쓰는 일은 없습니다.
# 순서도
순서도는 [Diagram Designer](http://logicnet.dk/DiagramDesigner/)를 이용해 작성했습니다.  
데이터 파일은 [이쪽](https://osdn.net/projects/emuera/wiki/flow/attach/flow1821.ddd) 

이하의 설명문 중에서 특별히 명시되어 있지 않은 경우는 문장의 주어는 Emuera.exe입니다.

## TITLE
시작해서 erb를 다 로드 하고 BEGIN TITLE 실행한 후.  
![TITLE 순서도](https://github.com/mosochu/EmueraKWiki/blob/master/src/title.gif "TITLE")  
@SYSTEM_TITLE이 정의되어 있으면 그것을 호출, 그 외에는 아무것도 안 합니다.  
@SYSTEM_TITLE중 BEGIN명령과 LOADDATA명령이 이루어지지 않고 RETURN되면 다음에 실행할 작업이 없어 오류로 종료됩니다.

@SYSTEM_TITLE이 정의되지 않으면 기본값으로 제목 처리를 한다.  
기본값의 타이틀 화면의 "[0]처음부터 시작"등의 문자는 변경 가능하다.  
상세한 내용은 [[_replace.csv|replace]]를 참조.

"[0]처음부터 시작"이 선택되었을 경우, 우선 데이터를 초기화한다.  
구체적으로는 STR과 PRINTLV의 초기값 설정(RESETDATA명령과 같음), ADDCHARA 0등.  
다음으로 BEGIN FIRST를 실행해 FIRST로 이동합니다.

"[1]로드하고 시작"이 선택된 경우 @TITLE_LOADGAME가 정의되어 있으면 그것을 로드한다.  
정의되어 있지 않으면 기본값의 로드 화면을 표시합니다.  
LOADGAME에서 불리는 화면과는 미묘하게 다릅니다.

## FIRST
타이틀 화면에서 "[0]처음부터 시작"을 택했을 때, 및 BEGIN FIRST실행 후.  
@EVENTFIRST내에서 BEGIN명령을 하지 않은 경우, 다음에 실행할 작업이 없어 오류로 종료됩니다.  
![FIRST 순서도](https://github.com/mosochu/EmueraKWiki/blob/master/src/first.gif "FIRST")  

## SHOP
로드 후 및 BEGIN SHOP 실행 후.  
로드 후의 경우 @EVENTSHOP 처리를 하지 않습니다.  
![SHOP 순서도](https://github.com/mosochu/EmueraKWiki/blob/master/src/shop.gif "SHOP")  


@SHOW_SHOP호출 후에 입력을 요구한다.
이 입력에서 0~99가 입력되면 구입 처리, 그밖의 값이 입력되면 @USERSHOP을 호출합니다.  
이 범위는 _replace.csv에 의해 변경 가능하다.상세한 내용은 [replace _replace.csv]를 참조.  
또한 PRINT_ITEMSHOP명령으로 표시되는 아이템의 범위는 ITEMNAME와 ITEMSALES의 크기중 작은 값으로 처리됩니다(기본값은 1000).

구매 처리가 불린 경우 대응되는 ITEMSALES가 0이 아닌지, MONEY가 ITEMPRICE보다 큰지  판정한다.  
구입판정에 실패하면 다시 입력을 요구한다.  
eramaker에서는 구입에 실패했을 경우 @SHOW_SHOP부터 다시 시작했습니다.

구입 판정에 성공할 경우 BOUGHT변수가 ITEM번호를 대입하고 ITEM:BOUGHT를 1 늘리고 MONEY를 ITEMPRICE:BOUGHT만 줄인다.  
@EVENTBUY를 호출, @SHOW_SHOP으로 돌아간다.

어디선가 BEGIN 명령이 이뤄지지 않는 한 SHOP에서 나오지는 않는다.

## TRAIN
BEGIN TRAIN 실행 후.
![TRAIN 순서도](https://github.com/mosochu/EmueraKWiki/blob/master/src/train.gif "TRAIN")  


우선 일부 변수의 초기화를 실시한다.  
구체적으로는 ASSIPLAY:0에 0을 대입하고, PREVCOM:0, NEXTCOM:0에 -1을 대입한다.  
또 TFLAG를 모두 0으로 모든 캐릭터의 GOTJUEL, TEQUIP, EX, PALAM, SOURCE을 모두 0으로 합니다.  
끝으로 모든 캐릭터의 STAIN:2에 2, STAIN:3에 1, STAIN:4에 8, 그 밖에는 0을 대입한다.

TRAIN을 나올 때는 초기화를 하지 않기 때문에 SHOP에서 세이브하면 세이브 데이터에 이들 값이 남게 된다.  
@SAVEINFO등으로 캐릭터 GOTJUEL, TEQUIP, EX, PALAM등에 0을 대입하는 것으로 세이브 데이터의 크기를 줄일 수 있다.  

NEXTCOM에 음수 값을 대입했을 경우의 동작은 심각한 결함이 있기 때문에 여기서는 해설하지 않습니다.  
Emuera의 NEXTCOM은 기존 코드의 동작을 위의 결함을 포함해 재현할 목적으로 구현된 것으로 새로 이용하는 것은 지양해야 합니다.  
CALLTRAIN 명령에 관해서는 [[확장 명령어|excom]]를 참조하세요.

@SHOW_STATUS호출 후에 실행 가능한 TRAIN을 표시합니다.  
TRAINNAME이 정의된 것을 @COM_ABLExx를 찾습니다.  
탐색 범위(그림의 MAX_TRAIN)은 Emuera에서는 VariableSize.csv에서 지정한 TRAINNAME의 범위까지, eramaker라면 2147483647까지.  
@COM_ABLExx가 정의되지 않거나 0 이외의 값을 반환한다면 실행 가능하므로 TRAINNAME을 표시한다.  
@COM_ABLExx가 0을 반환한다면 실행할 수 없으므로 TRAINNAME을 표시하지 않는다.  
이 때 실행 여부를 기억한다.(실행 시 다시 @COM_ABLExx를 호출하지 않음.)

TRAINNAME의 표시가 끝나면 @SHOW_USERCOM을 불러낸다.  
@SHOW_USERCOM 후, 입력하기 전에 UP, DOWN, LOSEBASE을 초기화한다.  
이후 입력을 요구한다.

입력 결과를 앞의 @COM_ABLExx의 결과와 비교, 실행 가능한 명령인 경우 대응하는 @COMxx를 호출합니다.  
우선 SELECTCOM변수에 TRAIN번호를 대입하고 모든 캐릭터의 NOWEX의 모든 값를 0으로 한다.  
다음에 @EVENTCOM을 호출 이후에 대응하는 @COM을 불러낸다.  
@COM이 0이 아닌 값을 반환했다면 @SOURCE_CHECK @EVENTCOMEND를 호출 @SHOW_STATUS로 돌아온다.  
@SOURCE_CHECK가 끝난 뒤 @EVENTCOMEND 호출 전에 모든 캐릭터의 SOURCE의 모든 요소를 0으로 한다.  
@SOURCE_CHECK가 끝난 뒤@EVENTCOMEND가 존재하지 않거나 @EVENTCOMEND에서 한번도 WAIT명령이 없는 경우 @SHOW_STATUS의 직전에 WAIT를 발생시킨다.  
@COM이 0을 반환했다면 @SHOW_STATUS에 돌아옵니다.  
또한 UPCHECK명령이 실행되면 TARGET의 PALAM에 UP과 DOWN의 값이 가·감산되고 UP과 DOWN 모두 0이 대입됩니다.  

입력 결과가 실행 가능한 명령이 아니면 @USERCOM을 호출 @SHOW_STATUS에 돌아옵니다.

어디선가 BEGIN 명령을 하지 않는 한, TRAIN에서 나오지는 않는다.

## ABLUP
BEGIN ABLUP 실행 후.  
![ABLUP 순서도](https://github.com/mosochu/EmueraKWiki/blob/master/src/)ablup.gif "ABLUP")  


@SHOW_JUEL, @SHOW_ABLUP_SELECT를 호출해 입력을 요구한다.

입력이 0~99의 범위 내인 경우 해당되는 @ABLUP을 찾는다.  
해당되는 @ABLUP이 정의되어 있으면 @ABLUP을 호출 @SHOW_JUEL로 돌아간다.  
정의되지 않은 경우 다시 입력을 요구한다.  
eramaker에서는 정의되지 않을 경우 @SHOW_JUEL부터 다시 시작했습니다.

입력이 0~99의 범위 밖일 경우 @USERABLUP을 호출 @SHOW_JUEL로 돌아간다.  
Emuera1.705현재는 이 범위를 바꾸는 방법은 없다.

어디선가 BEGIN 명령을 하지 않는 한 ABLUP에서 나오지는 않는다.

## AFTERTRAIN
BEGIN AFTERTRAIN 실행후  
@EVENTEND에서 BEGIN명령이 없는 경우, 다음에 실행하는 작업이 없어 에러로 종료됩니다.  
![AFTERTRAIN 순서도](https://github.com/mosochu/EmueraKWiki/blob/master/src/)aftertrain.gif "AFTERTRAIN")  


## TURND
BEGIN TURNEND실행후  
@EVENTTURNEND내에서 BEGIN명령을 하지 않은 경우, 다음에 실행하는 작업이 없어 에러로 종료됩니다.  
![TURND 순서도](https://github.com/mosochu/EmueraKWiki/blob/master/src/)turnend.gif "TURND")  


## LOADGAME
LOADGAME 명령 실행 시.  
BEGIN 명령은 RETURN 명령을 포함하고 BEGIN 다음 문장은 실행되지 않지만 LOADDATA와 SAVEDATA 명령은 CALL 명령과 마찬가지로 원래 위치로 돌아옵니다.  
단, LOAD가 실행되었을 경우는 원래의 위치를 잊고 LOADDATAEND로 이동합니다.  
![LOADGAME 순서도](https://github.com/mosochu/EmueraKWiki/blob/master/src/)loadgame.gif "LOADGAME")  

## SAVEGAME
SAVEGAME 명령 실행 시.  
@SAVEINFO을 불러내는 타이밍은 실제로 세이브하기 직전이다.  
![SAVEGAME 순서도](https://github.com/mosochu/EmueraKWiki/blob/master/src/)savegame.gif "SAVEGAME")  



## LOADDATAEND
LOADGAME에서 LOAD가 실행된 후 및 LOADDATA 명령 실행 후.  
LOAD가 이루어진 시점에서 호출 중인 함수 등 지금까지의 상태는 모두 삭제된다.  
![LOADDATAEND 순서도](https://github.com/mosochu/EmueraKWiki/blob/master/src/)loaddataend.gif "LOADDATAEND")  


eramaker에서는 아무것도 하지 않고, @SHOW_SHOP로 이동합니다.  
Emuera에서는 @SYSTEM_LOADEND가 정의되어 있다면 @SYSTEM_LOADEND를 실행한다.  
@SYSTEM_LOADEND 종료까지 BEGIN명령이 있으면 그곳으로 이동합니다.  
아니면 @EVENTLOAD가 정의되어 있다면 @EVENTLOAD를 실행합니다.

@EVENTLOAD종료까지 BEGIN명령을 하면 그곳으로 이동합니다.  
BEGIN명령이 없으면 정상적으로 @SHOW_SHOP에 이동합니다.
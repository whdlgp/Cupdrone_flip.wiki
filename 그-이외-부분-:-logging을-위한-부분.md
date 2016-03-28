# DataFlash 의 필요성

## 값좀 저장해보고 싶었어요

pidFlip함수(Flip 동작을 포함하고 있는 함수)를 본 유저라면 이상한 주석이 하나 있는것을 알아차릴 것이다.

```cpp
static void pidFlip(void)
{
	static uint8_t flipStep;

	flipStep = flipStepScheduler();

	//logging(flipStep);

	flipStateMachine(flipStep);
}

```

저 'logging' 함수는 과연 무엇일까. 또한 [[flipStepScheduler]]에서 잠깐 언급하였던 LOGGING 명령을 어디다 쓸까 한 유저도 있을 것이다. 

logging 관련 부분은 필자가 학술적으로 소형드론을 이용하다보니 만든 디버깅용 코드라고 보면 된다.

CupDrone은 보드 자체에 SD카드나 외부ROM 과 같은 저장소가 없다. 학술적으로 이용하려면 값을 저장하고 그래프도 그려보고 해야하는데 값을 볼 수 없는것이다.  
'Serial 케이블 같은것을 연결해서 보면 되지 않느냐' 하겠지만, 일단 이 드론을 공중재비(Flip) 돌려야 한다.

![](http://i.imgur.com/reQ29z9.png)

그래서 생각한 것이, 드론의 전원을 off 하기 전에 임시로 RAM에 저장해두었다가, 조종기로 값을 받아 SD카드에 저장하는 것이다.  
당연히 필자가 개인적으로 사용할 생각에 그다지 썩 보기좋은 코드는 아니다.  
필자와 비슷한 목적으로 LOGGING 기능이 필요할 경우 구현에 참고해주면 고마울것이다.

```cpp
oid logging(uint8_t step)
{
	//for logging
	static uint16_t lineNum = 0;
	static uint16_t lineMax = 0;
	static logData log[600];

	static uint8_t startLogging = 0;
	static uint8_t preStep = pidControl;

	//for logging
	if(preStep != step)
	{
		if(preStep == pidControl) //Start Logging in dump
			startLogging = 1;
		else if(step == pidControl) //Stop Logging in dump
			startLogging = 0;
	}
	preStep = step;

	if(startLogging)
	{
		static uint8_t timeTic = 0; // 1tic means 3.5ms
		timeTic++;
		if(timeTic > 1)
		{
			timeTic = 0;

			log[lineNum].step = step;
			log[lineNum].data = angle2(step,angle[ROLL]);
			//log[lineNum].data = angle[ROLL];
			//log[lineNum].data = gyroData[ROLL] >> 2;
			lineNum++;

			lineMax = lineNum;
		}
	}
	else
		lineNum = 0;


	//if(serialTotalBytesWaiting(core.debugport) > 0)
	if(logFlag)
	{
		static uint8_t timeTic = 0;
		static uint16_t lineCount = 0;
		uint8_t sendData[3];

		timeTic++;
		if(timeTic > 13)
		{
			timeTic = 0;

			sendData[0] = log[lineCount].step;
			sendData[1] = log[lineCount].data >> 8;
			sendData[2] = log[lineCount].data & 0xff;

			serialWrite(core.mainport, '$');
			serialWrite(core.mainport, 'M');
			serialWrite(core.mainport, sendData[0]);
			serialWrite(core.mainport, sendData[1]);
			serialWrite(core.mainport, sendData[2]);
			lineCount++;

			if(lineCount == lineMax)
			{
				lineCount = 0;
				logFlag = 0;
			}
		}
	}
}
/**************************************************/
```

데이터를 logging 하는 과정을 좀 살펴보면 

1. 일단 RAM에 데이터를 임시로 저장해둔다.
2. LOGGING 명령어가 올때까지 기다린다(시스템을 아예 정지시키는건 아니다).
3. 명령어가 오면 Bluetooth(core.mainport)로 간단한 프로토콜을 만들어 보낸다.
4. 조종기에서 이 값을 받아 잘 파싱한다.
5. SD카드에 잘 넣는다.

이 순서에 유의하며 본다면 이해에 큰 문제가 없으리라 본다. (그래주면 좋겠다.)

## 일단 RAM에 데이터를 임시로 저장

logging 함수 내부에 다음과 같은 구문이 보일 것이다.

```cpp
	//for logging
	if(preStep != step)
	{
		if(preStep == pidControl) //Start Logging in dump
			startLogging = 1;
		else if(step == pidControl) //Stop Logging in dump
			startLogging = 0;
	}
	preStep = step;
```

이전 step(단계)와 지금 step을 비교하는 부분인데, 날아다니다가 Flip중일때만 로깅하려고 조건문을 걸었다.  
startLogging 값이 1 이면 RAM에 저장하고, 0 이면 안한다.

```cpp
	if(startLogging)
	{
		static uint8_t timeTic = 0; // 1tic means 3.5ms
		timeTic++;
		if(timeTic > 1)
		{
			timeTic = 0;

			log[lineNum].step = step;
			log[lineNum].data = angle2(step,angle[ROLL]);
			//log[lineNum].data = angle[ROLL];
			//log[lineNum].data = gyroData[ROLL] >> 2;
			lineNum++;

			lineMax = lineNum;
		}
	}
	else
		lineNum = 0;
```

startLogging 변수가 1일때 log 구조체 배열에 값을 저장하는 코드이다.  
필자는 추정된 각도와 각속도가 필요했기 때문에 angle값과 gyroData값을 보내도록 했다.

```cpp
typedef struct logData
{
	uint8_t step;
	int16_t data;
} logData;
```

구조체 내용은 심플하다. data에 저장될 내용들은 대부분 16비트의 크기가 필요해서 int16_t(signed 16비트 공간)으로 선언했다.

위의 log 구조체에 값을 넣는 부분을 잘 보면 angle2 라는 함수가 있는데, 이름에 특별한 의미가 있는것은 아니다(마땅한 이름이 없어서,,,).  
[[flipStepScheduler]]에서 언급했듯이 추정된 각도는 0~360 degree로 예쁘게 나오지 않는다. 필자는 플립하는 동안 0~360와 같이 이쁘게 보고 싶었기 때문에 별도로 함수를 만들었다.

반환하는 값은 0~3600좀 넘게 나온다.(10을 곱해서 소수점 아래 첫째 자리 까지)
3600보다 좀 넘게 나오는 이유는 최종적으로 pidControl로 돌아오면서 발생하는 '흔들림' 때문이다. (이걸 잡아야 하는데,,,)
어느쪽이든 16비트를 이용해야 함은 변하지 않는다.

```cpp
int16_t angle2(uint8_t step, int16_t angle)
``` 
```
step  : 현재 단계
angle : 자세 추정에 의해 계산된 각도
```
```cpp
int16_t angle2(uint8_t step, int16_t angle)
{
	int16_t returnval = 0;

	switch(step)
	{
	case acceleration:
		returnval = -angle;
		break;
	case startRotate:
		returnval = -angle;
		break;
	case coast:
		if(angle < 0)
			returnval = -angle;
		else
			returnval = 3600-angle;
		break;
	case stopRotate:
		returnval = 3600-angle;
		break;
	case recovery:
		returnval = 3600-angle;
		break;
	}
	return returnval;
}
```

이제 값을 RAM에 임시로 저장했으니, 명령어가 올때까지 대기해보자  

## 명령어 받기

[[flipStepScheduler]]에서 기술한 내용과 일치한다고 봐도 무방하다.

일단 조종기 쪽에서 값좀 보내달라고 명령을 보내야 한다.
[[flipStepScheduler]]에서 기술한 내용과 같이 아두이노를 이용한 조종기로 값을 보내보자.

```cpp
void rightBottonState()
{
	static uint8_t preState = release;
	static uint8_t currentState = release;

	currentState = bottonRead[rightBotton];

	if(currentState != preState)
	{
		if(currentState == pressed)
		{
			Serial.write('$');
			Serial.write('M');
			Serial.write('<');
			Serial.write(0);
			Serial.write(148);
			Serial.write(148);
		}
	}

	preState = currentState;
}
```

여기서는 148이라는 명령어를 보내는데, Flip용 명령어 때와 마찬가지로 그냥 임의로 정한 값이다.  
이제 이 명령을 받아 잘 처리하기만 하면 된다.

serial.c 파일 내부에 다음과 같이 LOGGING 명령어를 추가해준다. 앞선 문서에서 다룬 내용이라 자세한 내용은 생략한다.

```cpp
#if defined(SKYROVER)
#define MSP_LOGGING				 148	//데이터 로깅 때문에 추가
#define MSP_FLIP				 149	//플립 모드 때문에 추가
```

```cpp
static void evaluateCommand(void)
{
    uint32_t i, tmp, junk;
    uint8_t wp_no;
    int32_t lat = 0, lon = 0, alt = 0;
    
    #if defined(SKYROVER)
    uint16_t      serialRcValue[8];
    unsigned char auxChannels;
    unsigned char aux;
    #endif

    switch (cmdMSP) {


    //-- for SKYROVER
    //
   #if defined(SKYROVER)

    case MSP_LOGGING:
 	   logFlagControl();
 	   break;
```

logFlagControl함수는 mw.c 에 logging 함수 근처에 위치하고 있으며, logFlag 를 관리한다.
logFlag 값이 1이 될 경우 조종기로 적절한 프로토콜을 구성해 보내게 된다.

## 값 보내기
```cpp
	if(logFlag)
	{
		static uint8_t timeTic = 0;
		static uint16_t lineCount = 0;
		uint8_t sendData[3];

		timeTic++;
		if(timeTic > 13)
		{
			timeTic = 0;

			sendData[0] = log[lineCount].step;
			sendData[1] = log[lineCount].data >> 8;
			sendData[2] = log[lineCount].data & 0xff;

			serialWrite(core.mainport, '$');
			serialWrite(core.mainport, 'M');
			serialWrite(core.mainport, sendData[0]);
			serialWrite(core.mainport, sendData[1]);
			serialWrite(core.mainport, sendData[2]);
			lineCount++;

			if(lineCount == lineMax)
			{
				lineCount = 0;
				logFlag = 0;
			}
		}
	}
```

기본적으로 Serial 통신을 이용하기 때문에 기존 MCU로 Serial 통신을 다뤄왔다면 큰 문제는 없을 것이다. 
1바이트 단위로 통신하기 때문에 2바이트(16비트)를 2개로 쪼개는 작업이 필요하다.

```cpp
			sendData[1] = log[lineCount].data >> 8;
			sendData[2] = log[lineCount].data & 0xff;
```

이후 내부에 드라이버로 마련된 Serial 관련 함수로 보내기만 하면 된다.

```cpp
			serialWrite(core.mainport, '$');
			serialWrite(core.mainport, 'M');
			serialWrite(core.mainport, sendData[0]);
			serialWrite(core.mainport, sendData[1]);
			serialWrite(core.mainport, sendData[2]);
```

필자의 경우 단계적으로 Flip 동작을 구현했기 때문에 각각의 단계값도 같이 보내기로 하였다. 

## 조종기로 값 받기

```cpp
uint8_t receiveData(uint8_t buf[])
{
	enum
	{
		IDLE = 0,
		HEADER_START,
		HEADER_DATA
	};

	char input;
	static uint8_t state = IDLE;
	uint8_t returnVal = 0;

	if(Serial.available())
	{
		input = Serial.read();

		switch(state)
		{
		case IDLE:
			state = (input == '$') ? HEADER_START : IDLE;
			break;
		case HEADER_START:
			state = (input == 'M') ? HEADER_DATA : IDLE;
			break;
		case HEADER_DATA:
			static uint8_t i = 0;
			buf[i] = input;
			i++;
			if(i == 3)
			{
				i = 0;
				state = IDLE;
				returnVal = 1;
			}
		}
	}

	return returnVal;
}
```

문자열 "$M"을 받으면 데이터를 저장하기 시작한다.  
MSP 에서 따온 방법으로, 더 간단하게 만들었다고 생각하면 된다. 그만큼 손실될 가능성은 있지만 모듈의 신뢰성을 믿는다.

```cpp
		switch(state)
		{
		case IDLE:
			state = (input == '$') ? HEADER_START : IDLE;
			break;
		case HEADER_START:
			state = (input == 'M') ? HEADER_DATA : IDLE;
			break;
		case HEADER_DATA:
			static uint8_t i = 0;
			buf[i] = input;
			i++;
			if(i == 3)
			{
				i = 0;
				state = IDLE;
				returnVal = 1;
			}
		}
```

어차피 data size는 3바이트로 고정되어 있고, 데이터 3개만 순차적으로 저장하면 되기에 코드를 이해하는데는 무리가 없을것이라 본다.
받은 데이터는 buf 라는 배열에 잠깐 저장해둔다.

## 받은 데이터를 SD 카드에 저장

```cpp
void writeSD(uint8_t buf[])
{
	uint8_t step;
	int16_t data;
	char str[20];

	step = buf[0];
	data = (buf[1] << 8) | buf[2];
	sprintf(str, "%d	%d\r\n", step, data);

	File file;
	file = SD.open("log.txt", FILE_WRITE);

	if(file)
	{
		file.print(str);
		file.close();
	}
}
```

일반적으로 FAT과 같은 파일시스템을 이용하는데 있어 다음만 주의해주면 된다.
* 일단 파일을 열고 본다. 없으면 파일 생성
* 값을 쓴다. 문자 하나만 써도 좋고 문자열 단위로 써도 된다.
* 파일을 닫기 전에 flush 를 해준다.
* 잘 닫는다.

SD라이브러리의 경우 아두이노 개발환경 자체에 내장되어있는 라이브러리가 꽤나 쓸만하다. 

우선 16비트를 8비트로 쪼개서 보냈었으니, 다시 붙여준다.

```cpp
	data = (buf[1] << 8) | buf[2];
```

텍스트 파일로 예쁘게 저장할 것이기에 sprintf 표준함수로 아스키 값으로 변환 해준다.

```cpp
	sprintf(str, "%d	%d\r\n", step, data);
```
윈도우즈에서의 개행은 \r\n으로 개행해야 하므로 이 점 주의하도록 하자.  
나중에 텍스트 파일을 엑셀로 붙여넣기 할 경우 데이터를 tap 문자로 구분하면 손쉽게 붙여넣기 가능하다.

이제 위의 파일시스템 사용법을 생각하면서 텍스트 파일로 저장한다.

```cpp
	File file;
	file = SD.open("log.txt", FILE_WRITE);

	if(file)
	{
		file.print(str);
		file.close();
	}
```

이때 아두이노의 close함수(파일 닫는 함수)는 flush 기능을 내장하고 있다. 굳이 flush 하지 않아도 되므로 안심하도록.

데이터가 SD카드에 잘 저장된 것을 확인한다.

## SD카드 라이브러리에 대해 잠깐,,,

아두이노의 SD카드 라이브러리는 인식률이 꽤나 좋다. 32GB 용량의 SD카드도 인식을 할 수 있다.

다만, 주의할 점이 있는데, 인식을 하더라도 용량을 제대로 인식하지 못할 가능성이 크다. 또한 직접 SD카드 모듈을 만들어 사용할 경우 꽤나 인식이 안됬다(필자 경험). 

필자에 경우 인터넷에서 2천원 안짝으로 파는 간단한 SD카드 홀더 모듈을 구매해서 사용했다. 16GB microSD카드도 이용해보고 했지만, 고작 텍스트 파일 하나 만드는데 저정도 용량까지 필요도 없다. 그냥 굴러다니는 2GB짜리 옛날 네비 SD카드 쓰자(인터넷에서 내비 SD카드로 싼값에 팔기도 한다). 

참고로 자작 모듈(전압 분배기)로 microSD카드를 이용할 경우, 필자는 극악의 인식률을 보여줬다. 모듈 쓰는것을 권장하거나 모듈의 회로도를 이용하기를 권한다.
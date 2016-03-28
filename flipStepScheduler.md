#flipStepScheduler 관련 부분

## flipStepScheduler

```cpp
uint8_t flipStepScheduler()
{
	static uint8_t step = pidControl;
	static int16_t currentAngle;
	currentAngle = angleAdjust(angle[ROLL], clockWise);

	switch(step)
	{
	case pidControl:
		step = gotoFlip();
		break;

	case acceleration:
		step = timePassed(acceleration	, startRotate	, 143					);
		break;

	case startRotate:
		step = anglePassed(startRotate	, coast			, currentAngle	, 600	);
		break;

	case coast:
		step = anglePassed(coast		, stopRotate	, currentAngle	, -1500	);
		break;

	case stopRotate:
		step = anglePassed(stopRotate	, recovery		, currentAngle	, -200	);
		break;

	case recovery:
		step = timePassed(recovery		, pidControl	, 143					);
		break;
	}

	return step;
}
```

[[소스의 대략적 구조]] 에서 말했듯이, 현재 단계가 무엇인지 정하고 알려주는 부분이다. 예로 요일을 알려준다면 월요일이란 것을 알려준다. 월요일날 무엇을 할지는 신경쓰지 않는다.  
현재 acceleration 이란 단계를 진행해야 함은 알려주지만, acceleration 단계에서 뭘 해야 하는지는 알려주지 않는다. 
각 단계를 정하기 위한 조건은 별도의 함수를 이용한다. 다양한 조건을 이용할 수 있겠지만 필자는 다음 방법을 사용하였다.

* 특정 버튼(커맨드)을 입력하였을 때
* 특정 시간이 지났을 때
* 특정 각도(360 degree 회전이므로)를 넘어갔을 때

위 세가지 방법 이외에 가속도나 특정 각속도 같은것을 이용할 수도 있을것 같지만, 각도와 시간을 이용한 방법이 가장 직관적인 방법이라 판단하고 위 방법을 사용하였다.

## 특정 버튼(커맨드)을 입력하였을 때

특정 버튼이나 동작을 하였을 때 실행하기 위해서는, 그 동작이 시스템 내부 어떤 변수 등을 변화시켜야 한다.
드론에 직접 버튼을 달아 사용하는 방법도 있겠으나 위험한 방법이라 판단하고, 외부 조종기 등을 이용하였다.

필자의 경우 내부에 내장된 MSP(MultiWii Serial Protocol)을 이용하였는데, 이용하는 법은 다음과 같다.

![](http://i.imgur.com/m6aoJnA.png)

체크섬 연산을 통해 신뢰성을 확보하면서, 크게 복잡하지 않은 프로토콜이다. 문자열 처리에 익숙한 유저라면 큰 어려움 없이 응용할 수 있을 것이다. 

아두이노를 이용하여 조종기를 만들고, 간단하게 플립용 명령을 구현해 보았다.
```cpp
void leftBottonState()
{
	static uint8_t preState = release;
	static uint8_t currentState = release;

	currentState = bottonRead[leftBotton];

	if(currentState != preState)
	{
		if(currentState == pressed)
		{
			Serial.write('$');
			Serial.write('M');
			Serial.write('<');
			Serial.write(0);
			Serial.write(149);
			Serial.write(149);
		}
	}

	preState = currentState;
}
```

버튼이 눌린 시점에 시작용 문자열 "$M<"을 보낸다. 플립을 위한 명령 이외에 데이터는 보내지 않으므로 data size는 0이다.  
149는 필자가 flip을 위해 임의로 정한 명령어로, 따로 정해진 것은 아니다.  
마지막 체크섬은 cmd, data size, data 들을 XOR 연산으로 체크섬 하지만 cmd(명령어) 하나 뿐이므로 체크섬은 cmd 값이 된다.

이렇게 문자열을 보낸다면 드론쪽에서는 이 명령어를 처리하도록 해야 한다.  
명령어를 처리하는 부분은 serial.c 파일 내부에서 확인할 수 있다. SkyRover(컵드론)에서 쓰이는 명령어 또한 이곳에서 찾아볼 수 있다.
serial.c 파일 내부 약 34번 정도 줄에 SkyRover(컵드론) 관련 명령어들이 있으며, 필자는 이곳에 FLIP과 LOGGING 이라는 명령을 추가했다.  
(LOGGING은 SD카드 등으로 조종기에 로깅하기 위한 명령어로, 필자가 개인적으로 사용하기 위해 추가한것이다.)

```cpp
#if defined(SKYROVER)
#define MSP_LOGGING				 148	//데이터 로깅 때문에 추가
#define MSP_FLIP				 149	//플립 모드 때문에 추가

#define MSP_SET_RAW_RC_TINY      150   //in message          4 rc chan
#define MSP_ARM                  151
#define MSP_DISARM               152
#define MSP_TRIM_UP              153
#define MSP_TRIM_DOWN            154
#define MSP_TRIM_LEFT            155
#define MSP_TRIM_RIGHT           156

#define MSP_TRIM_UP_FAST         157
#define MSP_TRIM_DOWN_FAST       158
#define MSP_TRIM_LEFT_FAST       159
#define MSP_TRIM_RIGHT_FAST      160

#define MSP_READ_TEST_PARAM      189
#define MSP_SET_TEST_PARAM       190

#define MSP_READ_TEST_PARAM      189
#define MSP_HEX_NANO             199
#endif
```

명령어를 분류하고 처리하는 부분은 serial.c 내부에 evaluateCommand 라는 함수에서 찾아볼 수 있다.  
필자가 추가한 명령어 부분만 보면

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

    case MSP_FLIP:
 	   flipFlagControl();
 	   break;
```

만약 FLIP명령을 받았다면 flipFlagControl 이라는 함수를 실행하도록 되어있다.  
  
해당 함수는 mw.c 에 flipStepScheduler 가 위치한 곳 근처에 선언해두었다.

```cpp
uint8_t flipStateFlag = 0;

void flipFlagControl()
{
	flipStateFlag = 1;
}
``` 

위에 flipFlagControl 함수가 관리하는 flipStateFlag 변수는 acceleration 단계가 되기 위한 조건, gotoFlip 함수에서 이용하고 있다.

```cpp
uint8_t gotoFlip()
{
	//if((rcCommand[THROTTLE] > 1400) && (rcCommand[ROLL] < -100))
	if(flipStateFlag)
	{
		flipStateFlag = 0;
		return acceleration;
	}
	else
		return pidControl;
}
```

처음에는 별도의 버튼을 마련하는것이 번거로워 조이스틱 값으로 조건을 만들었으나, 필자가 조종을 잘 못하였기 때문에 버튼을 만들게 되었다.  

## 특정 시간이 지났을 때

```cpp
uint8_t timePassed(uint8_t currentStep, uint8_t nextStep, uint16_t targetTime)
```
```
* currentStep 현재 단계 (조건이 만족되기 전)
* nextStep    다음 단계 (조건이 만족된 후)
* targetTime  목표하는 시간
```

목표하는 시간이 지났을 때 다음 단계를 반환한다.  
목표하는 시간은 1 = 3.5ms 로 계산하면 된다.(loop 한번 돌때 3.5ms에 근접하도록 동작하므로)  
즉, 143 이라면 143*3.5 = 500.5 ms(약 0.5초) 

```cpp
uint8_t timePassed(uint8_t currentStep, uint8_t nextStep, uint16_t targetTime)
{
	static uint8_t timeTic = 0;
	// 1 timeTic means 3.5ms

	timeTic++;
	if(timeTic > targetTime)
	{
		timeTic = 0;
		return nextStep;
	}
	else
	{
		return currentStep;
	}
}
```

## 특정 각도(360 degree 회전이므로)를 넘어갔을 때

```cpp
uint8_t anglePassed(uint8_t currentStep, uint8_t nextStep, int16_t currentAngle, int16_t targetAngle)
```
```
* currentStep   현재 단계 (조건이 만족되기 전)
* nextStep      다음 단계 (조건이 만족된 후)
* currentAngle  측정된 각도 (드론 내부의 자세추정 값을 이용했다.)
* targetAngle   목표하는 각도 (측정된 각도와 비교한다.)
```

![](http://i.imgur.com/tvmMskl.png)  
직관적으로 생각하였을 때 시작시 각도가 0 degree, 끝날 때 각도가 360 degree가 될 것이다.
하지만 360 -> 0 degree로 바뀔 때 등을 고려하고, 이미 자체적으로 자세 제어를 위해 각도를 계산하고 있기 때문에 이를 이용한다.

회전은 드론을 앞에서 보았을 때 시계 방향으로 회전하는것을 기준으로, 내부에서 추정하고 있는 각도는

![](http://i.imgur.com/F2OgSml.png)

위 이미지와 같이 0 ~ -1800으로 점점 값이 감소하다 -1800에서 1800으로 넘어간다. 그리고 1800에서 다시 0도로 감소한다.  
(반시계로 돌린다면 0 ~ 1800 -> -1800 ~ 0)  
예로  
0, -1, -2, ... -1800, 1800, 1799, ... 0  
순서로 값이 순차적으로 진행된다.

나만 그런것일지 모르겠지만 값이 감소하는 방향으로 진행하는것은 왠지 보기 불편하다.  
필자의 경우 다음 그림과 같이 진행하는 방향으로 값이 진행되도록 하였다.

![](http://i.imgur.com/ZJVgcbx.png)

이와 같이 할 경우  
0, 1, 2, ... 1800, -1800, -1799, ... 0  
순서로 값이 진행된다.

(더 햇갈리게 만들었다면 죄송합니다.)

이 경우 시계 방향으로 돌 경우 추정되는 값에 음수가 붙어야 하므로

```cpp
int16_t angleAdjust(int16_t angle, uint8_t direction)
{
	if(direction == clockWise)
		return -angle;
	else
		return angle;
}
```

다음과 같이 경우에 따라 -를 붙여주는 함수를 만들었다. flipStepScheduler 함수가 시작할 때 내부에서 처음 실행하는 부분.

이렇게 변환된 각도를 anglePassed 함수는 currentAngle 인자로 받아 이용한다.

```cpp
uint8_t anglePassed(uint8_t currentStep, uint8_t nextStep, int16_t currentAngle, int16_t targetAngle)
{
	if(targetAngle <0)
	{
		if((currentAngle < 0) && (currentAngle > targetAngle))
			return nextStep;
		else
			return currentStep;
	}
	else
	{
		if((currentAngle >= 0) && (currentAngle > targetAngle))
			return nextStep;
		else
			return currentStep;
	}
}
```
## flipStepScheduler 의 switch 문이 의미하는 바

위와 같은 내용을 기반으로 flipStepScheduler 코드를 보면 다음과 같이 단계를 결정함을 알 수 있다.
```
* pidControl   -> acceleration  : 버튼이 눌렸을 때
* acceleration -> startRotate   : 특정 시간이 지났을 때 (약 0.5초)
* startRotate  -> coast         : 특정 각도를 넘어갔을 때 (60도)
* coast        -> stopRotate    : 특정 각도를 넘어갔을 때 (-150도)
* stopRotate   -> recovery      : 특정 각도를 넘어갔을 때 (-20도)
* recovery     -> pidControl    : 특정 시간이 지났을 때 (약 0.5초)
```

이상으로 flipStepScheduler 의 부분이 끝이 났다.
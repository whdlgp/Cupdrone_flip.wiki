# 디버깅용 print 코드의 필요성

## 으어어 값좀 보고 싶었어요

mw.c 의 loop문 내부 거의 맨 아래쪽에 보면 다음과 같은 주석이 보일 것이다.

```cpp
/* For seeing some data of drone
         * debugCommand	: 'rcCommand' array
         * debugAngle	: estimated Angles, range [-1800:1800]
         * debugMotor	: distributed motor power '1000' means 'no power'
         * debugRcdata	: 'rcData' array
         * debugAxisPID	: 'axisPID' array, output data of PID controller
         *
         * '20' means 20*3.5 millisecond(printing period)
         * Use ONE debugPrint.
         */
        //debugPrint(debugCommand, 20);
        //debugPrint(debugAngle, 20);
        //debugPrint(debugMotor, 20);
        //debugPrint(debugRcdata, 20);
		//debugPrint(debugAxisPID, 20);
		//debugPrint(debugAngleRate, 25);

```

debugPrint앞에 '//'를 지울 경우 debugPrint 함수를 사용하게 된다.  
인자로 사용되는 값에 대한 설명은 주석으로 간단하게 작성되어 있다. 주 용도는 드론 내부의 rcCommand 배열이나 자세 추정되어 나온 결과물 등을 관찰하기 위함이다.

그리 문서화가 잘 되어있다고 보긴 어려워서(잘 되있는 것이 있더라도 아마 찾기 좀 힘들것이다.) 직접 값을 관찰하기 디버깅 하기 위한 print 함수를 작성해 놓았다. 

필요없다면 무시해도 상관없지만 쓰고싶으면 사용하면 된다. 

```cpp
void debugPrint(uint8_t debugMode, uint8_t counterMax)
```
```
debugMode  : 어떤 값을 print할지 결정하는 인자
counterMax : 띄우는 주기를 설정하는 인자, 1은 3.5ms 를 의미한다.
```

```cpp
/********************Debug code********************/
#define debugCommand	0
#define debugAngle		1
#define debugMotor		2
#define debugRcdata		3
#define debugAxisPID	4
#define debugAngleRate	5

static uint8_t debugCounter = 0;
void debugPrint(uint8_t debugMode, uint8_t counterMax)
{
	switch(debugMode)
	{
	case debugCommand:
		debugCounter++;
		if(debugCounter > counterMax)
		{
			Hw_VCom_Printf("roll: %d, pitch: %d, yaw: %d, throttle: %d", rcCommand[ROLL], rcCommand[PITCH], rcCommand[YAW], rcCommand[THROTTLE]);
			debugCounter = 0;
		}
		break;

	case debugAngle:
		debugCounter++;
		if(debugCounter > counterMax)
		{
			Hw_VCom_Printf("roll: %d, pitch: %d", angle[ROLL], angle[PITCH]);
			debugCounter = 0;
		}
		break;

	case debugMotor:
		debugCounter++;
		if(debugCounter > counterMax)
		{
			Hw_VCom_Printf("motor0: %d, motor1: %d, motor2: %d, motor3: %d", motor[0], motor[1], motor[2], motor[3]);
			debugCounter = 0;
		}
		break;

	case debugRcdata:
		debugCounter++;
		if(debugCounter > counterMax)
		{
			Hw_VCom_Printf("roll: %d, pitch: %d, yaw: %d, throttle: %d", rcData[ROLL], rcData[PITCH], rcData[YAW], rcData[THROTTLE]);
			debugCounter = 0;
		}
		break;

	case debugAxisPID:
		debugCounter++;
		if(debugCounter > counterMax)
		{
			Hw_VCom_Printf("roll: %d, pitch: %d, yaw: %d", axisPID[ROLL], axisPID[PITCH], axisPID[YAW]);
			debugCounter = 0;
		}
		break;

	case debugAngleRate:
		debugCounter++;
		if(debugCounter > counterMax)
		{
			Hw_VCom_Printf("roll: %d, pitch: %d, yaw: %d", gyroData[ROLL], gyroData[PITCH], gyroData[YAW]);
			debugCounter = 0;
		}
		break;
	}
}
/**************************************************/
```

주의할 점은, 한번에 여러 debugPrint를 활성화 하지 말도록.
함수 내부 debugCounter 가 static으로 선언되어. debugMode 인자에 관계없이 1씩 증가하기 때문이다.
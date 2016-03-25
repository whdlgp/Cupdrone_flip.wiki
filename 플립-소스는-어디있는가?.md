### 드론 소스는 어떤 구조로 되어있는가?

![](http://i.imgur.com/FM6K686.png)

드론 소스는 크게 다음과 같은 구조로 되어있다고 볼 수 있다.

* 센서를 읽어드려 자세/위치를 추정
* 명령을 받아 처리
* 명령값과 추정된 자세/위치를 비교, 제어 수행

Flip 동작을 수행하기 위한 전략은 다음과 같다.

* Flip을 위한 명령을 받는다
* Flip과 관련된 부분이 ROLL, PITCH, YAW와 같은 자세관련 값을 수정한다.
* 수정된 값으로 각도(degree) 또는 각속도(degree/sec)를 제어한다.

비유하자면, 사람이 조종기를 이용해 직접 수동으로 Flip 동작을 하는데, 그 명령하는 순서를 자동화 한 것이라 볼 수 있다.

![](http://i.imgur.com/dY8YqSA.png)

조종기는 기본적으로 계속해서 ROLL, PITCH, YAW 값을 보내게 되고, 평소에는 이 값을 이용하게 된다.
Flip 명령을 받아 수행하는 동안에는 조종기에서 받는 값이 아닌, 드론 내부에 저장된 Flip 동작용 값을 이용하게 된다.
짧게 말해, 조종기에서 보내던 값을 Flip용 값으로 '바꿔치기' 한다고 보면 된다.

### 소스 내부중 어디에 위치하는가?

Flip을 구현한 소스는 별도의 파일로 분리하지 않고, mw.c 내부에서 구현하였다.
관련 명령어는 serial.c 내부의 SkyRover 관련 명령어가 정의되어 있는 부분에 추가되어있다.

아래 소스는 mw.c 에 있는 Flip 소스의 주된 부분이다. BaseFlight는 아두이노에 기반을 둔 프로젝트이기 때문에 loop문이 main이라 볼 수 있으며, 해당 소스는 이 loop문 윗쪽에 위치한다.

```cpp
// **********************
// FlipMode Area Start
// **********************

// **********************
// Steps of flip maneuver
// 1. pidControl	-	Stabilize with PID controller
// 2. acceleration	-	Accelerate up at near-maximum collective acceleration(throttle)
// 3. startRotate	-	start rotating
// 4. coast			-	Accelerate down at near-minimum collective acceleration(throttle)
// 5. stopRotate	-	For stopping, accelerate up in opposite direction of rotating, similar to 'brake' of car
// 6. recovery		- 	recovery attitude, throttle
//
// in pidControl steps, We use manual flight mode.
// **********************

// **********************
// 플립 동작의 순서
// 1. pidControl	-	PID 컨트롤러를 이용하여 자세제어
// 2. acceleration	-	최고치에 근접하게 총 가속도(throttle)를 증가
// 3. startRotate	-	회전시작
// 4. coast			-	최저치에 근접하게 총 가속도(throttle)를 감소
// 5. stopRotate	-	회전을 멈추기 위해 도는방향에 반대방향으로 가속도를 증가, 자동차의 '제동걸기'와 유사
// 6. recovery		- 	자세와 총 가속도(Throttle) 회복
//
// pidControl 단계에서 수동 제어 모드(일반 모드)를 이용합니다.
// **********************

enum
{
	acceleration = 0,
	startRotate		,
	coast			,
	stopRotate		,
	recovery		,

	pidControl		,//연산의 편의상
};

/*************PID Controller for Flip**************/

// wrapper function for use pid_controller pointer as constant in flipState table
// flipState 테이블의 초기화 시 pid_controller 함수포인터로 초기화 하기 위한 래퍼 함수
void pidPrimary(void)
{
	pid_controller();
}

// fake PID controller. just fix axisPID array. (Ex : in coast step)
// 가짜 PID 컨트롤러, axisPID 배열을 강제로 고정할 뿐 (Ex : coast 스탭에서)
void fixedPID(void)
{
	axisPID[ROLL] = 0;
	axisPID[PITCH] = 0;
	axisPID[YAW] = 0;
}

static void pidGyrorate(void)
{
	int16_t gyroRate[] 		= {0,0};
	int16_t rcCommandRate[] = {0,0};

	int16_t errorRate[] 	= {0,0};
	//int16_t preErrorRate[]		= {0,0};
	int16_t PTerm[] 		= {0,0};
	//int16_t ITerm[] 		= {0,0};
	//int16_t DTerm[]			= {0,0};

	//ROLL, PITCH
	uint8_t axis;
	for(axis = 0; axis < 2; axis++)
	{
		//Gyroscope's output data : -8192~8192(-2000~2000 deg/s).
		//So, gyroRate[axis] means almost -2000~2000 deg/s
		gyroRate[axis] = gyroData[axis] >> 2;
		//rcCommand's output data : -500~500
		//So, rcCommandRate[axis] means (rcCommand[axis] * 4), almost same range with gyroRate[axis]'s
		rcCommandRate[axis] = rcCommand[axis] << 2;

		errorRate[axis] = rcCommandRate[axis] - gyroRate[axis];

		PTerm[axis] = (errorRate[axis] * 68) >> 7 ;

		/*
		ITerm[axis] += errorRate[axis] >> 7;
		ITerm[axis] = constrain(ITerm[axis], -1000, 1000); // Wind up

		DTerm[axis] = errorRate[axis] - preErrorRate[axis];
		DTerm[axis] = (DTerm[axis]) >> 2;
		preErrorRate[axis] = errorRate[axis];
		*/

		axisPID[axis] = PTerm[axis];// + ITerm[axis] + DTerm[axis];
	}
}

/**************************************************/

/***************Flip State Machine*****************/

//TODO 	: THROTTLE을 최소(1000)로 하여도 기울일 경우 모터에 파워가 인가되는것을 확인
//fix	: THROTTLE_RAW 항목(rcData[THROTTLE])을 강제로 변경하도록 flipState와 동작함수 변경하여 강제로 모터파워오프
//		: rcData[THROTTLE] 이 mcfg.mincheck 미만일 경우 모터가 강제로 최저속도가 되도록 하는 코드 이용,
//		: mixer.c 의 mixerTable 함수 내부 if ((rcData[THROTTLE]) < mcfg.mincheck) 구문 참조
// ROLL 			: rcCommand[ROLL] 		, for PID Controller
// PITCH 			: rcCommand[PITCH]		, for PID Controller
// YAW 				: rcCommand[YAW]		, for PID Controller
// THROTTLE 		: rcCommand[THROTTLE]	, for PID Controller
// PID Controller 	: PID Controller (Ex : pidMultiWii, pidRewrite)
// THROTTLE_RAW 	: rcData[THROTTLE]		, for Stopping Motor(Ex : coast step)

typedef struct flipSet
{
	int16_t 				roll;
	int16_t 				pitch;
	int16_t 				yaw;
	int16_t 				throttle;
	pidControllerFuncPtr 	pid;

	int16_t					throttleRaw;
} flipSet;

flipSet flipState[] =
{
		//ROLL	 PITCH	 YAW	 THROTTLE  PID Controller	THROTTLE_RAW
		{0		, 0		, 0		, 2000	, pidPrimary		, 2000		}, 	// acceleration
		{-200	, 0		, 0		, 1500	, pidGyrorate		, 1500		},	// startRotate
		{0		, 0		, 0		, 1150	, fixedPID			, 1150		}, 	// coast
		{-160	, 0		, 0		, 1500	, pidGyrorate		, 1500		},	// stopRotate
		{0		, 0		, 0		, 2000	, pidPrimary		, 2000		}   // recovery
};

// 동작함수, rcCommand, rcData에 넣을 값과 PID컨트롤러를 인자로 받는 함수
// 받은 인자를 통해 axisPID(PID를 통해 계산된 값)을 계산한다.
void axisPIDset(flipSet* flip)
{
	rcCommand[ROLL] 	= flip->roll;
	rcCommand[PITCH]	= flip->pitch;
	rcCommand[YAW] 		= flip->yaw;
	rcCommand[THROTTLE] = flip->throttle;

	flip->pid();

	rcData[THROTTLE] = flip->throttleRaw;
}

void flipStateMachine(uint8_t step)
{
	if(step == pidControl)
	{
		pidPrimary();
	}
	else
	{
		axisPIDset(&flipState[step]);
	}
}

/**************************************************/

/***************Flip Step Scheduler****************/

enum
{
	clockWise = 0,
	counterClockWIse,
};

uint8_t flipStateFlag = 0;

void flipFlagControl()
{
	flipStateFlag = 1;
}

int16_t angleAdjust(int16_t angle, uint8_t direction)
{
	if(direction == clockWise)
		return -angle;
	else
		return angle;
}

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

/**************************************************/

/*************for logging in flip******************/
uint8_t logFlag = 0;

void logFlagControl()
{
	logFlag = 1;
}

typedef struct logData
{
	uint8_t step;
	int16_t data;
} logData;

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

void logging(uint8_t step)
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

static void pidFlip(void)
{
	static uint8_t flipStep;

	flipStep = flipStepScheduler();

	//logging(flipStep);

	flipStateMachine(flipStep);
}

// **********************
// FlipMode Area End
// **********************
```

여기서는 소스에 관해서는 자세하게 다루지 않을 것이며, 자세한 내용은 뒤에 다루도록 할 것이다.
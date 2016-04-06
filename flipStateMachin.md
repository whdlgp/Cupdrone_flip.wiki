# flipStateMachine 관련 부분

## flipStateMachin
```cpp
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
```

flipStateMachin은 현재 단계에서 해야할 일을 결정하는 함수다.  
예로 현재 단계가 acceleration이라면, acceleration에 해당하는 설정값을 flipState에서 찾고, 그 값을 적용한다.
오늘이 월요일이라면 월요일날 할 일을 정리해서 넘겨준다고 보면 된다. 

pidControl 단계에서는 기존에 기본으로 사용하던 PID 컨트롤러를 이용한다.

## pidPrimary
```cpp
// wrapper function for use pid_controller pointer as constant in flipState table
// flipState 테이블의 초기화 시 pid_controller 함수포인터로 초기화 하기 위한 래퍼 함수
void pidPrimary(void)
{
	pid_controller();
}
```

## axisPIDset

```cpp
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
```

rcCommand, rcData가 의미하는 바는 다음과 같다.

```
rcCommand : 조종기에서 보낸 값이 가공되서 저장되는 곳
rcData    : rcCommand로 가공하기 전
```

사실 rcData는 현재로서는 큰 의미는 없다. 자세제어(PID 컨트롤러)에 영향을 미치지 않기 때문이다.  
해당 값은 단지 모터를 off시킬 필요성이 있을 때에만 의미가 있다. 소스내 주석 참조
rcData를 1100 정도로 하면 rcCommand가 어쨋든 모터는 강제로 off 된다.

```cpp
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
```

'기울일 경우 모터에 파워가 인가되는것을 확인' 이라는 구문은, PID 컨트롤 하면서 각도 차이가 날 경우(기울일 경우) 그 차이를 매꾸기 위해 한쪽 모터에 PWM 값을 크게 주는 것이다. 

필자는 처음에 coast 단계에서 아예 PWM값이 들어가지 않도록 하기 위해 rcData를 이용하였다. 그러나 차후 어느정도는 모터를 돌리기 위해(off 되었다 다시 회전하는데 시간이 걸리는 듯 해서) 이용하지 않게 되었고, PID컨트롤러 대신 가짜 함수를 끼워넣었다.  
(뭔소린지는 뒤에,,,)

## flipState 테이블

```cpp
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
```

flipState는 문서화의 편리함과 손쉬운 값 변경을 위해 테이블로 만들어 관리하게 되었다.

어떤 값으로 설정할 지, 어떤 PID 컨트롤러를 이용할 지 등의 정보를 담은 테이블이다.  
axisPIDset은 이 테이블을 기준으로 값을 설정하고 PID 컨트롤러를 실행하게 된다.

각 PID 컨트롤러는 다음을 위한 동작을 한다.

```
pidPrimary  : 기존에 있는 함수로, rcCommand에 저장된 각도를 유지하기 위해 동작한다.
pidGyrorate : 각속도(돌아가는 속도)를 제어한다. rcCommand에 저장된 각속도를 유지하기 위해 동작한다.
```

pidPrimary의 목표량이 되는 rcCommand는 -500~500 값을 가지고, pidMultiWii등 내장된 컨트롤러 에서 -50~50 degree를 의미한다.  
예로 250이면 25 degree를 유지하려 하고, -300이면 -30 degree를 유지하려 한다.

pidGyrorate는 각속도 제어를 위한 컨트롤러이다. 목표량이 되는 rcCommand는 -500~500(기존 컨트롤러와 맞추려고)를 가지고, -2000~2000 degree/sec 를 의미한다.  
예로 250이면 800 degree/sec 의 각속도를 유지하려 하고, -300이면 -1200 degree/sec 의 각속도를 유지하려 한다.

### pidGyrorate

```cpp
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
```

현제 각속도 컨트롤러는 P컨트롤러만 이용하고 있다. 개인값은 68/128 정도를 이용하고 있다.

원래 I컨트롤과 D컨트롤을 같이 이용하여 PID 컨트롤러를 구성하려 하였으나, 굳이 I와 D 컨트롤러를 이용하지 않아도 된다는 주위 분들의 조언으로 P 컨트롤러만 이용하고 있다. 

현재는 ROLL, PITCH 에 대해서만 P컨트롤을 하고 있다. 

### fixedPID
```cpp
// fake PID controller. just fix axisPID array. (Ex : in coast step)
// 가짜 PID 컨트롤러, axisPID 배열을 강제로 고정할 뿐 (Ex : coast 스탭에서)
void fixedPID(void)
{
	axisPID[ROLL] = 0;
	axisPID[PITCH] = 0;
	axisPID[YAW] = 0;
}
```

기존 PID 컨트롤러는 rcCommand의 THROTTLE 값을 0으로 하여도, 기울어지면(오차가 발생하면) 모터에 파워가 인가 된다.  
(THROTTLE 다 내렸는데 오차가 크면 한쪽 모터에 중간 이상의 속도로 회전한다는 소리.)

![](http://i.imgur.com/c7WiCtB.png)

이게 어디서 문제가 되냐면 coast 단계에서 문제가 된다.  
coast 단계에서는 기울어지다 못해 거의 뒤집어 지는데, 모터는 거의 0에 가까운 힘을 내야 하기 때문이다.

이를 해결하기 위해 초기에 rcData로 모터를 강제정지 시키는 방안을 생각했지만, 솔직히 이 방법이 마음에 들지도 않았다(원래 안 건들일 값을 억지로 건드는 거니까,,,).  
MultiWii의 PID 컨트롤러는 연산 결과를 axisPID 배열에 저장한다.
이후 이를 mixTable 이라는 함수가 처리하고 writeMotor를 통해 값을 최종적으로 모터를 돌린다.

![](http://i.imgur.com/K904Hgo.png)

즉, mixTable에 넘어가기 전 아예 0값을 줘버리자(PID 컨트롤러 결과를 0이라고 속이자)는 아이디어로 fixedPID(결과값이 무조건0인)를 사용하였다.

이 경우 rcCommand의 THROTTLE 값은 모터에 적용이 되지만, 그 이외 ROLL, PITCH, YAW는 무시된다.  
(THROTTLE 값의 경우 PID 컨트롤러 이외에 별도로 mixTable 에서 이용하고 있기 때문)

지금은 이 coast 단계를 아예 삭제할 것을 고려중이다. coast 단계가 존재함으로써 생기는 문제와 더불어, coast 단계가 굳이 필요하냐는 의견도 나오고 있기 때문이다. 


# flipStateMachine의 내용이 의미하는 바

flipStateMachine 으로 '단계'와 '단계에서 할 일'을 분리하는 의미가 가장 크다. 또한 테이블을 만들어 그나마 체계적으로 관리해보자는 의도도 있다.

테이블을 통해 각 단계에서 사용할 PID 컨트롤러와 설정값을 손쉽게 바꿀 수 있고, 눈으로 보기 편하다는 점이 가장 큰 장점이다.
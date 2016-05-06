# 기존 로깅 관련 부분 수정 사항
## 변경의 필요성

### 동시에 로깅할 데이터

변경 전 logging 기능에는 8비트의 단계 정보, 16비트의 저장할 데이터 2개 한 세트로 최대 400개 정도의 세트를 로깅할 수 있었다.
하지만 로깅할 데이터 2개로는 조금 부족한 느낌이 있어 3개로 늘리기로 하였다.

예로 PID 컨트롤러의 PTerm, ITerm, DTerm을 관찰하고자 할때 등 2개보다는 3개를 동시에 로깅하는게 유리할 때가 있었기 때문이다. 

### 로깅할 데이터를 수집하는 방법

기존 로깅 방식중 가장 불편한 부분이었는데, 전역변수와 같은 공용자원만 관찰 가능하다는 것이다. 즉, 지역변수와 같이 함수 내부에서만 접근 가능한 변수는 logging으로 관찰할 수가 없었다. 

로깅 기능을 수정하게 된 가장 큰 이유이기도 하고, 로깅할 수 있는 범위를 넓히는게 좋다는 판단에서 수정하기로 결정하였다.
예로 PID 컨트롤러 내부에서만 통용되는 PTerm, DTerm 같은 변수중 어떤 변수가 더 크게 변화하는가를 관찰하고 싶을때,,, 등등

### 잡(?)스러운 코드 정리

이전 정도로 만족할 수도 있겠으나,,, 아무래도 막코딩한 느낌이 너무 강했고, 작성자 취향(?) 문제로 놔두기가 좀 그랬다.(...)
그래서 수정하기로 했다.

## 사용상의 변경사항 요약

* 데이터를 저장하는 공간이 16비트 공간 3개로 늘어났다.
* 지역변수를 관찰할 수 있도록 별도의 함수를 만들었다.

## 코드상의 변경사항 요약

* logging 코드를 구조체와 몇가지 함수로 분리했다.

## logging

```cpp
void logging(step)
{
	static logStruct LOG;

	logScheduler(&LOG, step);

	if(LOG.start)
	{
		//logRegister(0, angle2(step, angle[ROLL]));
		logRegister(2, axisPID[ROLL]);
		//logRegister(2, rcCommand[THROTTLE]);

		bufWrite(&LOG, step, logReg[0], logReg[1], logReg[2]/*gyroData[ROLL] >> 2*/);
	}

	if(logFlagRead())
	{
		dataSend(&LOG);
	}
}
```

전체 구조를 크게 3가지 부분으로 나누었다.

* 로깅을 할지 말지 결정하는 부분
* 임시버퍼에 저장할 부분
* 데이터를 조종기로 송신하는 부분

그 이외 필요에 의해 다음과 같은 기능이 추가됬다.

* 로깅할 데이터를 등록해주는 부분

### logStruct, logData

```cpp
typedef struct logData
{
	uint8_t step;
	int16_t data[3];
} logData;

typedef struct logStruct
{
	logData buf[300];

	uint8_t start;
	uint16_t count;
} logStruct;
```

C언어의 특징인 것인지, 이 사람들의 코딩 컨밴션인지 몰라도 이 프로젝트(MultiWii)는 전역변수를 자유롭게 선언하고 이용하는 듯 하다.
그래서 그런지, 어떤 부분에서 전역변수를 이용할 수 있고 어떤식으로 이용하고 있는지 관계가 명확하지 않은 경우가 많다.
위 구조체는 logging 관련 변수들을 좀 더 명확하게 구분해서 이용할 수 있도록 하는 차원에서 만든 구조체다. 

```
logData의 의미
step : 로깅하고있는 단계
data : 로깅할 데이터
```

```
logStruct의 의미
buf   : logData 선언해서 이용(최대 데이터 개수 등을 조절하는 의미도 포함)
start : 로깅을 할지 안 할지 결정하게 되는 플래그 변수
count : 로깅이 될 때마다 1씩 더해지는 변수(저장된 데이터 셋 개수로 봐도 무방하다)
```

어떤 함수에서만 사용될 변수는 대부분 static이나 auto 지역변수로 이용하고, 만약 logging 관련 함수들끼리 공용으로 사용해야 할 변수가 생가면 logStruct 내부에서 이용하도록 하고 있다.

### logScheduler

```cpp
void logScheduler(logStruct* LOG, uint8_t step)
{
	static uint8_t preStep = pidControl;

	if(preStep != step)
	{
		if(preStep == pidControl) //Start Logging in dump
		{
			//set start flag, reset count of logged data
			LOG->count = 0;
			LOG->start = 1;
		}
		else if(step == pidControl) //Stop Logging in dump
			LOG->start = 0;
	}
	preStep = step;
}
```

로깅을 언제 할 지 결정해주는 함수. 거창하게 scheduler라는 이름을 갖고 있지만 그냥 switch 역할로 봐도 된다. 
플립 하는 동안에만 logging을 하도록 되어 있다. 

플립을 다시 시작하게 될 경우 지금까지 저장된 데이터는 버리는 것으로 취급하고 다시 데이터를 처음부터 로깅하게 된다.
로깅을 시작한다는 의미로 start 변수를 셋, 로깅을 하지 않는다는 의미로 start 변수를 리셋하게 된다.

### bufWrite

```cpp
void bufWrite(logStruct* LOG, uint8_t step, int16_t data0, int16_t data1, int16_t data2)
{
	static uint8_t timeTic = 0; // 1tic means 3.5ms

	timeTic++;

	if(timeTic > 1) //7ms period, loop time: 3.5ms
	{
		timeTic = 0;

		LOG->buf[LOG->count].step = step;
		LOG->buf[LOG->count].data[0] = data0;
		LOG->buf[LOG->count].data[1] = data1;
		LOG->buf[LOG->count].data[2] = data2;

		LOG->count++;
	}
}
```

```
LOG  : logStruct에 접근
step : 저장할 단계
data0, data1, data2 : 저장할 데이터 값
```

logStruct내 logData에 접근해서 값을 저장해주는 함수이다. 현제 3.5ms 당 한 루프를 돌기 때문에 7ms 마다 로깅을 하도록 하였다. 


### dataSend

```cpp
void dataSend(logStruct* LOG)
{
	static uint16_t sendCount = 0;

	static uint8_t timeTic = 0;
	uint8_t sendData[7];

	timeTic++;
	if(timeTic > 13)
	{
		timeTic = 0;

		sendData[0] = LOG->buf[sendCount].step;

		sendData[1] = LOG->buf[sendCount].data[0] >> 8;
		sendData[2] = LOG->buf[sendCount].data[0] & 0xff;

		sendData[3] = LOG->buf[sendCount].data[1] >> 8;
		sendData[4] = LOG->buf[sendCount].data[1] & 0xff;

		sendData[5] = LOG->buf[sendCount].data[2] >> 8;
		sendData[6] = LOG->buf[sendCount].data[2] & 0xff;

		serialWrite(core.mainport, '$');
		serialWrite(core.mainport, 'M');
		serialWrite(core.mainport, sendData[0]);
		serialWrite(core.mainport, sendData[1]);
		serialWrite(core.mainport, sendData[2]);
		serialWrite(core.mainport, sendData[3]);
		serialWrite(core.mainport, sendData[4]);
		serialWrite(core.mainport, sendData[5]);
		serialWrite(core.mainport, sendData[6]);
		sendCount++;

		if(sendCount == LOG->count)
		{
			sendCount = 0;
			logFlagReset();
		}
	}
}
```

```
sendData       : 보낼 데이터를 8비트로 변환하여 보낸다.
sendCount      : 구조체 count 보낼 횟수로 보고, 1씩 증가하며 count가 될 때까지 보내기 위한 변수다.
logFlagReset() : 조종기에 의해 셋 된 logFlag를 다시 0으로 바꿔주는 함수 
```

먼저 16비트로 이루어진 데이터를 8비트 두개로 나누는 작업을 하게 된다.
그 후 나눠진 데이터를 내장된 UART 드라이버를 이용하여 송신한다.

## 관찰할 변수를 전달하는 함수

```cpp
void logRegister(uint8_t index, int16_t data)
{
	logReg[index] = data;
}
```

어떤 함수 내부의 지역변수와 같이 범위가 한정되있거나 관찰하기 곤란한 함수를 복사/전달해주는 함수.
포인터를 이용해 전달할 수도 있겠으나, 지역변수와 같이 이용 후 소멸하게 되는 함수의 값도 보존되어야하기 때문에 복사의 개념으로 이용한다. 

index의 경우 첫번쩨 대이터에 저장할 지, 두번쩨 대이터에 저장할 지, 세번쩨 데이터에 저장할 지를 결정하는 변수이고,
data는 말 그대로 저장할 데이터 이다.

```
logReg : 복사될 데이터가 저장되는 배열
index  : logReg에 이용될 index
data   : 복사 할 데이터
```

logReg 함수는 mw.c 파일에 상단 쪽에 위치하고 있다. 또한 logRegister 함수를 이용하기 위해 같이 선언했다.

```cpp
//플립 동작중 로깅을 위한 배열/함수, 다른 함수 내부에서 지역변수 등을 로깅하고 싶을 때 이용
int16_t logReg[3];
void logRegister(uint8_t index, int16_t data);
```

이용할 때는 아래와 같이 이용하면 된다.

```cpp

        PTerm -= (int32_t)gyroData[axis] * dynP8[axis] / 10 / 8; // 32 bits is needed for calculation
        delta = gyroData[axis] - lastGyro[axis];
        lastGyro[axis] = gyroData[axis];
        deltaSum = delta1[axis] + delta2[axis] + delta;
        delta2[axis] = delta1[axis];
        delta1[axis] = delta;
        DTerm = (deltaSum * dynD8[axis]) / 32;
        axisPID[axis] = PTerm + ITerm - DTerm;

        //각속도 PD제어기 로깅을 위해 추가
        if(axis == ROLL)
        {
        	logRegister(1, -((int32_t)gyroData[axis] * dynP8[axis] / 10 / 8) - DTerm);
        }
    }
}
```

1은 배열중 1번 부분에, 뒤에 기술한 데이터를 로깅하겠다는 의미이다. 

## logRegister의 남발 가능성

눈치챈 분들도 있겠지만, 이 logRegister 라는 함수에는 별도로 현제 logRegister 라는 함수가 몇번 이용되었는지 알 수 있는 장치가 없다.
변수를 3개로 제한한 이유중 하나이기도 하다. 3개 정도는 사용자가 몇번 사용되었는지 판단하고 실수를 줄일 수 있는 갯수라고 생각했기 때문이다. 
당연하겠지만 logRegister를 3번 이상 사용하는것은 자제하는것이 좋다.  
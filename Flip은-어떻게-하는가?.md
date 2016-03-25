### Flip 동작의 순서

Flip 동작은 체조 선수가 공중에서 회전 후 착지하는 과정과 유사하다.

이와 같은 동작에 관한 몇가지 논문이 있다.

***
S. Lupashin, A. Schöllig, A., M. Sherback,  and R. D'Andrea, "A simple learning strategy for high-speed quadrocopter multi-flips," Proc. of IEEE Robotics and Automation (ICRA), 2010.
***
***
B.Y.Lee, D.W.Yoo, M.J.Tahk, "Performance Comparison of Three Different Types of Attitude Control Systems of the Quad-Rotor UAV to Perform Flip Maneuver," International Journal of Aeronautical and Space Science, Vol.14, No.1, pp.58-66, March 2013
***

첫번째 논문은 드론의 Flip 동작을 5단계로 나누고, 드론의 물리적 모댈을 구하여 모터에 적용될 값을 물리학적으로 구하는 방법이며,
두번째 논문은 OpenLoop 제어, PD제어, Sliding Mode 제어 등을 이용하여 서로 비교하고 있다.

이 문서에서는 Flip 동작을 단계별로 나누어 제어하는 첫번째 논문 아이디어를 이용하고, 각 단계별로 각속도 제어기와 각도 제어기를 바꾸어가며 사용하였다.
소스 내부에도 간략하게 주석으로 comment가 있다.

```cpp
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
``` 

## pidControl 단계

![](http://i.imgur.com/iZi7AU8.png)

간단하게 일반 조종 모드로 생각하여도 무방한 단계이다.
조종기에서 받은 값으로 자세제어(또는 사용자가 지정한 모드)를 하는 단계이다. 
이때는 기본으로 지정된 PID 제어기(각도 제어기)를 이용한다.

## acceleration 단계

![](http://i.imgur.com/45AA3oM.png)

만약 Flip을 진행하라는 명령을 받게 되면, acceleration 단계로 진입하게 된다.
각도 제어기의 목표값을 수평으로 하고, 상승하는 단계이다.

앞서 소개된 논문에서는 조금 기울어진 상태로 상승하는데, 필자의 경우 제자리에서 상승하여도 최종적인 위치는 크게 변하지 않았기 때문에 수평을 유지하며 상승하도록 하였다.

## startRotate

![](http://i.imgur.com/QuoTifh.png) 

회전을 시작하는 단계이다. 
본 문서에서는 회전을 시작하기 위해 각속도 목표값을 지정하고, 각속도 컨트롤러를 이용하여 회전하도록 하였다.
(이 속도로 돌아라!)

## coast

![](http://i.imgur.com/okAeRq8.png)

회전 단계중 잠시 모터의 회전수를 최저치(또는 0)에 가깝도록 하는 단계이다.
이 과정에서 드론은 이 단계가 끝날때까지 관성으로 회전하게 된다.
Flip 동작의 특성상 드론의 위쪽이 바닥을 향하도록 하는 과정이 있을 수 밖에 없다.
이 과정에서 바닥으로 떨어지는것을 예방하기 위한 차원인 것 같다.

(사실 이 단계는 없어도 될것 같다.)

## stopRotate

![](http://i.imgur.com/xY3pJ5e.png)

회전을 멈추기 위해 회전 속도를 낮추는 단계이다. startRotate 단계와 마찬가지로 각속도 목표값을 지정후, 각속도 제어기를 이용한다.
각속도 목표값은 startRotate 에서 사용한 값보다 낮은 값을 사용한다. 

## recovery

![](http://i.imgur.com/45AA3oM.png)

회전을 멈춤과 동시에 수평을 유지하도록 각도 컨트롤러를 이용하고, THROTTLE을 증가시켜 추락하지 않도록 하는 단계이다.
드론이 Flip 동작을 수행하며 추락하는것을 방지하고, pidControl과 다시 이어지는 부분이다.

## 단계를 구별하는 기준 

일반 상태와 다름없는 pidControl을 제외하면 총 5단계로 이루어지게 된다. 
앞서 소개 된 논문 중 첫번째 논문에서는 물리학적 모델을 만들어, 각 단계에 머무를 시간을 계산하였다.

본 문서에서는 시간이 아닌 드론 자체에서 측정된 각도를 기반으로 단계를 나누고자 한다.

![](http://i.imgur.com/BN7VK3v.png)

위 그림은 드론이 360 degree를 회전한다고 하였을 때, 각 단계가 목표하는(끝나기위한) 위치를 대략적으로 표현해 본 그림이다.
각 위치가 반드시 위 그림과 일치해야 하는 것은 아니다. (사실상 필자도 감으로 맞춘 위치이기 때문에,,,) 각도로 단계를 나눌 경우 직관적으로 '어느 위치가 되었을때 무슨 동작을 할까' 이해하기 편리하기 때문에 각도를 이용하여 단계를 나누기로 하였다.
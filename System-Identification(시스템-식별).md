# System Identification

소형 드론의 플립동작을 좀더 자세하게 분석하며 진행하기 위해 몇가지 간단한 System Identification을 해야 할 상황에 놓여져 있다.

## Mass Moment of Inertia 

Flip 동작은 공중에서 회전하는 동작이기 때문에, 실험으로 사용되는 드론의 각 축에 대한 관성 모맨트를 알아볼 필요성이 있다.

측정하는 방법에 대한 소개는 다음 YouTube 영상들을 참고하였다. 

[관성 모맨트 측정 - Brain Waves](https://www.youtube.com/watch?v=m9iHEanmNWc)  
[드론의 관성 모맨트 측정 관련 영상](https://www.youtube.com/watch?v=d5St2HG9FmQ)

실험에 사용하고 있는 드론(CupDrone)의 무게는 

약 ![](http://i.imgur.com/rAnOGY3.png)

관성 모맨트 측정에는 비틀림 진자(Bifilar Pendulum)를 이용하여 측정하였다.  
이를 이용할 경우 구하는 관성 모맨트는 

![](http://i.imgur.com/AxEpbSp.png)

이때 
* g : 중력가속도
* T : 주기
* b : 두 줄 사이의 거리의 반
* L : 줄의 길이  

이다.  
![](http://i.imgur.com/AwejX3e.png)

Yaw의 관성 모맨트를 측정할 때에는 큰 무리가 없었지만, Pitch와 Roll 측정시에 줄을 매달곳을 정하기가 힘들었다.
보드의 중앙쪽에 매달아야 하겠지만,,, 마땅히 중앙에 줄을 매달만한 방법이 떠오르지 않아 다음과 같이 매달았다.

Yaw축 관성 모맨트 측정시  
![](http://i.imgur.com/HVwlyYs.png) 

Roll, Pitch축 관성 모맨트 측정시  
![](http://i.imgur.com/u7SlGnt.png)


Yaw 축 관성 모맨트 측정 영상  
* https://youtu.be/Ws289FuWd7U  

Roll축 관성 모맨트 측정 영상  
* https://youtu.be/bi6H2yPYQac  

Pitch 축 관성 모맨트 측정 영상  
* https://youtu.be/Q6BVzIN7dK0  

한 축당 약 20번 정도 주기 T를 기록하였다.

![](http://i.imgur.com/FleNNBJ.png)  
![](http://i.imgur.com/uSvD7AH.png)  
![](http://i.imgur.com/N87pm0z.png)

두 줄 사이의 거리의 반 b와 줄의 길이 L은 다음과 같다.  
편의상 Roll, Pitch의 b와 L은 통일하기로 하였다.

![](http://i.imgur.com/EPCAbpn.png)  
![](http://i.imgur.com/Pos0T1G.png)  

![](http://i.imgur.com/kMAjzOl.png)  
![](http://i.imgur.com/N814WTK.png)

각 축에 대해, 앞서말한 식에 위 결과값을 대입해보면 다음과 같은 관성 모맨트 값이 계산 된다.  

![](http://i.imgur.com/NfbpzzY.png)  
![](http://i.imgur.com/iks29yl.png)  
![](http://i.imgur.com/h3W1g7H.png)  

거의 대칭에 가까운 Roll, Pitch 축에 대한 관성모맨트는 거의 같게 나왔다. 
측정된 관성모멘트로 현제 발생하는 의문점이나 문제를 해결할 수 있을지는,,, 아직까진 잘 모르겠다.
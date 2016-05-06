# 컵드론을 이용한 소형 드론의 FLIP 동작에 대한 wiki

**전체 드론 구조중 플립 동작을 위한 부분을 어떤식으로 배치하였고, 어떤 방식으로 구현하였는지 소개하는 글입니다.**  
**네이버 카페 OROCA 에서 오픈소스로 진행하였던 SkyRover Nano(BaseFlight 기반)을 이용하여 진행하였습니다.**  
**하드웨어는 SteamMaker 의 Cupdrone을 이용하였습니다.**

OROCA : http://cafe.naver.com/openrt  
SteamMaker : http://www.steammaker.co.kr

*조영광*
whdlgp@gmail.com

Welcome to the Cupdrone_flip wiki!

- [[eclipse 개발환경 관련]]

- [[Flip은 어떻게 하는가?]]
- [[Flip 소스는 어디있는가?]]
- [[소스의 대략적 구조]]
- [[flipStepScheduler]]
- [[flipStateMachin]]
- [[System Identification(시스템 식별)]]
- [[그 이외 부분 : 디버깅을 위한 debugPrint]]
- [[그 이외 부분 : logging을 위한 부분]]  
- [[그 이외 부분 : logging을 위한 부분(추가)]]
- [[해결해야 할 문제]]

- [[참고 : APM의 Flip 관련 소스]]
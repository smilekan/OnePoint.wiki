**샘플파일 링크**
https://github.com/msa-ez/example-food-delivery

**[질문정리]**
- 동기식 호출 fallback : real-time으로 작동하는지만 확인되면 됨
- CI/CD 하나만 해도 되는지 : CI/CD 구성 불필요
- 발표때 실시간 시연 필요한지, 자료로 대체해도 되는지 : 자료로 대체, 필요시 발표 후 개별 시연

**[옵션 구현 - 5점]**
- 폴리글랏 퍼시스턴스
 . Mysql, NoSQL 계열 DB 추가
 . application.yml에 dbms 설정하여 사용
 . nosql계열 AWS doc.DB

- 폴리글랏 프로그래밍
 . 일부 기능 multi language 구현 (파이썬등)


**[추가 구현 요건 정리]**

- 시나리오 추가요건
 . 동기식 호출 Fallback (질문필요)
 : deal - point 적립 
  1. 적립 거래 후 포인트 적립 실패 (point 서비스 down)
  2. point서비스 재기동 후 적립거래 시 Point 적립 정상 처리 확인

 . 비동기 호출
  :  member - point
  1. point 서비스 down후 회원 가입 처리 - 포인트 생성 불가 확인
  2. point 서비스 재기동 후 point 생성 상태 확인


[CI/CD] 
 
- **서킷 브레이킹** : feign + hystrix(처리시간 설정 후 CB가 서비스 Block)
  . application.yml 파일 hystrix 전역 설정 (610)
- 시나리오
  . Point 서비스 부하 설정 (400+ ~220)
   -> Point PrePersist에 sleep 설정
  . siege 부하 (100명, 60초) 수행 - CB 동작 확인
   -> 결과 확인 부하 테스트 중 HTTP 응답 (200->500 변경 CB작동 확인)
   -> 요청이 줄어들경우 다시 500 -> 200 -> 500 반복

- CB 테스트 후 seige Availability 확인 후 이를 개선하기 위한 추가설정
 . Retry 설정 (istio)  or 동적 Scale-out (reoplica 자동추가, HPA)
 . 추가 설정 후 동일 부하 Availability 개선 확인

- **오토스케일 아웃**
 . replica HPA설정 : point deploy 시 cpu 사용량 설정
  -> --cpu-percent=15
 . get deploy watch를 통해 부하시간동안 스케일 아웃 확인
 . seige availity 개선 확인

* **무정지 재배포**
 . autoscaler 및 CB설정 우선 제거 후 seige로 배포전 워크로드 모니터링
 . 부하 중 새버전 배포 진행 (kubectl set image~)
 . seige availity 100% 미만 확인 (70%정도) 
   ->k8s 급히 올려진 서비스를 ready로 인식하여 요청 실패건 때문
 . deployment.yaml의 rediness probe 설정하여 서비스 ready상태에서만 요청
 . 설정 후 서비스 요청(seige) 중 배포 진행
 . seige availity 100% 확인

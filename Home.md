1. ## Execute this program
- [Execute program](https://github.com/rbghrla/precourse-subway/blob/main/src/main/java/subway/Application.java)
+ [실행 결과](https://github.com/rbghrla/Calculate-subway-distance#%EC%97%AD-%EA%B4%80%EB%A6%AC)



2. ## Subway Domian

+ [Subway Section](https://github.com/rbghrla/precourse-subway/tree/main/src/main/java/subway/domain/Section)

- [Subway Line](https://github.com/rbghrla/precourse-subway/tree/main/src/main/java/subway/domain/line)

+ [Subway Station](https://github.com/rbghrla/precourse-subway/tree/main/src/main/java/subway/domain/station)

3. ## Exception
##### (선택할 수 없는 기능) 
+ [No such choice](https://github.com/rbghrla/precourse-subway/blob/main/src/main/java/subway/exception/NoSuchChoiceException.java) 
                
##### (존재 하지 않는 노선) 
- [No such Line](https://github.com/rbghrla/precourse-subway/blob/main/src/main/java/subway/exception/NoSuchLineException.java)
               
##### (존재 하지 않는 역) 
+ [No such Staiton](https://github.com/rbghrla/precourse-subway/blob/main/src/main/java/subway/exception/NoSuchStationException.java)
               
##### (출발역과 도착역이 동일)
- [Same station](https://github.com/rbghrla/precourse-subway/blob/main/src/main/java/subway/exception/SameStationException.java)



4. ## Start and End Program

[program view](https://github.com/rbghrla/precourse-subway/tree/main/src/main/java/subway/view)

4-1 [거리별 메세지 출력](https://github.com/rbghrla/Calculate-subway-distance/blob/main/src/main/java/subway/view/OutputView.java) 

5. ## Others

* #### 다중 그래프 (multi graph) 를 이용한 거리계산 코드.
[multi graph](https://github.com/rbghrla/precourse-subway/blob/main/src/main/java/subway/domain/Section/SectionRepository.java)

* #### 자신의 지역 지하철로 이름을 변경 하고 싶은 경우.
[switch name](https://github.com/rbghrla/precourse-subway/blob/main/src/main/java/subway/domain/station/StationRepository.java)
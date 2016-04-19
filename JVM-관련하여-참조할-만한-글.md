가장 기본 ) 자바 가비지 콜렉션 = http://d2.naver.com/helloworld/1329

GC 튜닝 - http://d2.naver.com/helloworld/37111

자바 애플리케이션 성능 튜닝의 도(道) - http://d2.naver.com/helloworld/184615

트러블 슈팅 가이드 - http://blog.naver.com/PostView.nhn?blogId=bumsukoh&logNo=110126495155&categoryNo=22&parentCategoryNo=0&viewDate=&currentPage=1&postListTopCurrentPage=1&from=postView&userTopListOpen=true&userTopListCount=5&userTopListManageOpen=false&userTopListCurrentPage=1

GC 로그 : http://greatkim91.tistory.com/99

----


GC 튜닝이 필요없는 경우

-Xms 옵션과 –Xmx 옵션으로메모리크기를지정했다.
-server 옵션이포함되어있다.
시스템에 Timeout 로그와같은로그가남지않는다.


Minor GC의처리시간이빠르다(50ms내외).
Minor GC 주기가빈번하지않다(10초내외).
Full GC의처리시간이빠르다(보통1초이내).
Full GC 주기가빈번하지않다(10분에 1회).


한 가지 주의할 점은, GC 상황을 확인 할 때 Minor GC와 Full GC의 시간만 보면 안 된다는 점이다. GC가 수행되는 횟수도 확인해야 한다.


==============


표 1 GC 튜닝 시 기본적으로 학인해야 하는 JVM 옵션

힙(heap) 영역 크기	
-Xms	JVM 시작 시 힙 영역 크기
-Xmx	최대 힙 영역 크기

New 영역의 크기	
-XX:NewRatio	New영역과 Old 영역의 비율
-XX:NewSize		New영역의 크기
-XX:SurvivorRatio	Eden 영역과 Survivor 영역의 비율

-Dfile.encoding=UTF-8 -Xms1G -Xmx1G -XX:+UseParalleloldGC -d64 -server 

-verbose:gc 
--Xloggc:/usr/share/tomcat8/logs/gc.log
-XX:+PrintGCDetails -XX:+PrintGCTime




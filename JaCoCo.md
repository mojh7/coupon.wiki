JaCoCo 플러그인 추가

```
plugins {
    jacoco
}

jacoco {
    toolVersion = "0.8.8"
}
```

JaCoCo에서 Task `jacocoTestReport`, `jacocoTestCoverageVerification` 가 있습니다

`jacocoTestReport`는 바이너리 커버리지 결과를 html, xml, csv 같이 읽기 좋은 형태로 리포트를 생성합니다
SonarQube 와 연동를 위해 xml 리포트 생성을 허용해줍시다

`jacocoTestCoverageVerification` Task는 설정해놓은 원하는 테스트 커버리지 기준을 만족하는지 확인할 수 있습니다.


JaCoCo 설정
```
tasks.jacocoTestReport {
    reports {
        // 아래처럼 생성하길 원하는 리포트 형태를 true/false로 정할 수 있습니다.
        html.isEnabled = true
        xml.isEnabled = true
        csv.isEnabled = false

        // 리포트를 생성할 경로를 지정할 수 있습니다
        html.destination = file("$buildDir/jacoco/jacocoHtml")
        xml.destination = file("$buildDir/jacoco/jacocoTest.xml")
    }
}

tasks.jacocoTestCoverageVerification {
    violationRules {
        rule {
            element = "CLASS"

            limit {
                counter = "BRANCH"
                value = "COVEREDRATIO"
                minimum = 0.75.toBigDecimal()
            }

            limit {
                counter = "LINE"
                value = "COVEREDRATIO"
                minimum = 0.75.toBigDecimal()
            }
        }
    }
}
```

참고

- https://blog.leocat.kr/notes/2020/02/02/jacoco-config-jacoco-for-kotlin-and-java-project
- https://docs.gradle.org/current/userguide/jacoco_plugin.html
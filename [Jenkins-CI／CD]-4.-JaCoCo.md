## JaCoCo 플러그인 추가

build.gradle.kts 기준

```
plugins {
    jacoco
}

jacoco {
    toolVersion = "0.8.8"
}
```

## JaCoCo Task

JaCoCo는 `jacocoTestReport`와 `jacocoTestCoverageVerification` Task가 있습니다

`jacocoTestReport`는 바이너리 커버리지 결과를 html, xml, csv 같이 읽기 좋은 형태로 리포트를 생성합니다

`jacocoTestCoverageVerification` Task는 원하는 테스트 커버리지 기준을 설정하여 만족하는지 확인할 수 있습니다

## JacocoTestReport

필요에 따라 보고싶은 리포트 파일 확장자마다 true/false로 설정하고 경로를 따로 설정 해줄 수 있습니다

해당 프로젝트에서는 SonarQube와 연동를 위해 xml 확장자 리포트 생성을 허용했습니다

JaCoCo 설정
```
tasks.jacocoTestReport {
    reports {
        // 생성하길 원하는 리포트 형태를 true/false로 지정
        html.isEnabled = true
        xml.isEnabled = true
        csv.isEnabled = false

        // 리포트 생성 경로 지정
        html.destination = file("$buildDir/jacoco/jacocoHtml")
        xml.destination = file("$buildDir/jacoco/jacocoTest.xml")
    }
}
```

## JacocoTestCoverageVerification 

```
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
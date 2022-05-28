JaCoCo 플러그인 추가

```
plugins {
    jacoco
}

jacoco {
    toolVersion = "0.8.8"
}
```

JaCoCo 설정
```
tasks.jacocoTestReport {
    reports {
        html.isEnabled = true
        xml.isEnabled = true
        csv.isEnabled = false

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
                minimum = 0.00.toBigDecimal()
            }

            limit {
                counter = "LINE"
                value = "COVEREDRATIO"
                minimum = 0.00.toBigDecimal()
            }
        }
    }
}
```
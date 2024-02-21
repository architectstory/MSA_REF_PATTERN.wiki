## build.gradle

``` java
bootJar {
    archiveFileName = 'MSA_REF_BIZ_PAYMENT.jar'
}
configurations {
    all {
        exclude group: 'org.springframework.boot', module: 'spring-boot-starter-logging'
    }
}
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-web'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'

    //h2db
    implementation 'com.h2database:h2:2.2.224'

    //test
    testImplementation platform('org.junit:junit-bom:5.9.1')
    testImplementation 'org.junit.jupiter:junit-jupiter'

    //lombok
    implementation 'org.projectlombok:lombok:1.18.26'
    annotationProcessor 'org.projectlombok:lombok:1.18.26'

    testCompileOnly 'org.projectlombok:lombok:1.18.26'
    testAnnotationProcessor 'org.projectlombok:lombok:1.18.26'

    //logging
    implementation 'org.springframework.boot:spring-boot-starter-log4j2'

    //swagger
    implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.1.0'
    implementation 'org.hibernate.validator:hibernate-validator:8.0.0.Final'
} 
```

## application.yml
``` java
server:
  port: 8082

spring:
  application:
    name: MSA_REF_BIZ_PAYMENT
  mvc:
    pathmatch:
      matching-strategy: ant_path_matcher

  datasource:
    hikari:
      jdbc-url: jdbc:h2:mem:MSA;DB_CLOSE_DELAY=-1;LOCK_TIMEOUT=2500;AUTOCOMMIT=OFF;DATABASE_TO_UPPER=true;
      username: sa
      password:
      driver-class-name: org.h2.Driver
      maximum-pool-size: 10
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
      pool-name: HikariCP
      read-only: false
      connection-test-query: select 1
  h2:
    console:
      enabled: true
      path: /h2console
      settings:
        web-allow-others: true
        trace: false
  jpa:
    database-platform: org.hibernate.dialect.H2Dialect
    defer-datasource-initialization: true

logging:
  config: classpath:log4j2.xml

springdoc:
  version: v1.0.0
  packages-to-scan: com.samsungsds
  swagger-ui:
    enabled: true
    path: /swagger-ui.html
    try-it-out-enabled: false
    filter: false
    syntax-highlight:
      activated: true
    operations-sorter: method
    tag-sorter: alpha
  api-docs:
    path: /api-docs
    groups:
      enabled: true
    cache:
      disabled: true
    default-consumes-media-type: application/json:charset=UTF-8
    default-produces-media-type: application/json:charset=UTF-8
```

## data.sql
``` java
DROP TABLE IF EXISTS TB_PAYMENT;
CREATE TABLE TB_PAYMENT(ID INT PRIMARY KEY AUTO_INCREMENT, ORIGIN VARCHAR(255), TYPE VARCHAR(255), COUNT INT, COST INT)
```

## log4j2.xml
```
<?xml version="1.0" encoding="UTF-8"?>

<configuration status="info">

    <Appenders>
        <!-- 콜솔 -->
        <Console name="console" target="SYSTEM_OUT">
            <PatternLayout pattern="%d{yyyy-MM-dd hh:mm:ss} %5p [%c] %m%n"/>
        </Console>
    </Appenders>

    <loggers>
        <root level="info" additivity="true">
            <AppenderRef ref="console"/>
        </root>
        <Logger level="debug" name="com.samsungsds.msa">
            <AppenderRef ref="console" />
        </Logger>
    </loggers>

</configuration>
```

## PaymentController

``` java
package com.samsungsds.msa.biz.payment.application;

import com.samsungsds.msa.biz.payment.domain.PaymentService;
import lombok.extern.log4j.Log4j2;
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.nio.charset.Charset;
import java.util.List;

@RestController
@RequestMapping("/rest/api/v1/payment")
@Log4j2
public class PaymentController {

    private final Logger logger = LogManager.getLogger(PaymentController.class);

    @Autowired
    PaymentService paymentService;


    @PostMapping
    public void createPayment(PaymentDTO paymentDTO){
        paymentService.createPayment(paymentDTO);
    }

    @GetMapping
    public ResponseEntity<List<PaymentDTO>> readPayment(){
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(new MediaType("application","json", Charset.forName("UTF-8")));
        return new ResponseEntity<>(paymentService.readPayment(), headers, HttpStatus.OK);
    }

    @PutMapping
    public void updatePayment(PaymentDTO paymentDTO){
        paymentService.updatePayment(paymentDTO);
    }

    @DeleteMapping
    public void deletePayment(PaymentDTO paymentDTO){
        paymentService.deletePayment(paymentDTO);
    }
}
```

## PaymentDTO
``` java
package com.samsungsds.msa.biz.payment.application;

import lombok.Data;

@Data
public class PaymentDTO {
    private long id;
    private String origin;
    private String type;
    private int count;
    private int cost;
}
```

## PaymentAggregate
``` java
package com.samsungsds.msa.biz.payment.domain;


import lombok.Data;

@Data
public class PaymentAggregate {
    private long id;
    private String origin;
    private String type;
    private int count;
    private int cost;

    public PaymentAggregate createPayment(PaymentVO paymentVO){
        this.setId(paymentVO.getId());
        this.setType(paymentVO.getType());
        this.setCost(paymentVO.getCost());
        this.setCount(paymentVO.getCount());
        this.setOrigin(paymentVO.getOrigin());
        return this;
    }
    public void updatePayment(PaymentVO paymentVO){
        this.setId(paymentVO.getId());
        this.setType(paymentVO.getType());
        this.setCost(paymentVO.getCost());
        this.setCount(paymentVO.getCount());
        this.setOrigin(paymentVO.getOrigin());
    }

    public void deletePayment(PaymentVO paymentVO){
        this.setId(paymentVO.getId());
        this.setType(paymentVO.getType());
        this.setCost(paymentVO.getCost());
        this.setCount(paymentVO.getCount());
        this.setOrigin(paymentVO.getOrigin());
    }
}
```

## PaymentRepository
``` java
package com.samsungsds.msa.biz.payment.domain;

import java.util.List;

public interface PaymentRepository {
    void createPayment(PaymentAggregate paymentAggregate);

    List<PaymentAggregate> readPayment();

    void updatePayment(PaymentAggregate paymentAggregate);

    void deletePayment(PaymentAggregate paymentAggregate);
}
``` 

## PaymentService
``` java
package com.samsungsds.msa.biz.payment.domain;

import com.samsungsds.msa.biz.payment.application.PaymentDTO;

import java.util.List;

public interface PaymentService {

    void createPayment(PaymentDTO paymentDTO);
    List<PaymentDTO> readPayment();
    void updatePayment(PaymentDTO paymentDTO);
    void deletePayment(PaymentDTO paymentDTO);
}
```

## PaymentServiceImpl
``` java
package com.samsungsds.msa.biz.payment.domain;

import com.samsungsds.msa.biz.payment.application.PaymentDTO;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.List;

@Service
public class PaymentServiceImpl implements PaymentService {

    private PaymentRepository paymentRepository;
    public PaymentServiceImpl(PaymentRepository paymentRepository){
        this.paymentRepository = paymentRepository;
    }

    @Override
    public void createPayment(PaymentDTO paymentDTO) {
        PaymentAggregate paymentAggregate = new PaymentAggregate();

        PaymentVO paymentVO = new PaymentVO();
        paymentVO.setId(paymentDTO.getId());
        paymentVO.setOrigin(paymentDTO.getOrigin());
        paymentVO.setType(paymentDTO.getType());
        paymentVO.setCount(paymentDTO.getCount());
        paymentVO.setCost(paymentDTO.getCost());

        paymentAggregate.createPayment(paymentVO);

        paymentRepository.createPayment(paymentAggregate);
    }
    @Override
    public List<PaymentDTO> readPayment() {

        List<PaymentAggregate> paymentAggregateList = paymentRepository.readPayment();

        List<PaymentDTO> paymentDTOList = new ArrayList<>();
        for(PaymentAggregate paymentAggregate : paymentAggregateList){
            PaymentDTO paymentDTO = new PaymentDTO();
            paymentDTO.setId(paymentAggregate.getId());
            paymentDTO.setOrigin(paymentAggregate.getOrigin());
            paymentDTO.setType(paymentAggregate.getType());
            paymentDTO.setCount(paymentAggregate.getCount());
            paymentDTO.setCost(paymentAggregate.getCost());

            paymentDTOList.add(paymentDTO);
        }
        return paymentDTOList;
    }
    @Override
    public void updatePayment(PaymentDTO paymentDTO) {

        PaymentAggregate paymentAggregate = new PaymentAggregate();

        PaymentVO paymentVO = new PaymentVO();
        paymentVO.setId(paymentDTO.getId());
        paymentVO.setType(paymentDTO.getType());
        paymentVO.setCount(paymentDTO.getCount());
        paymentVO.setCost(paymentDTO.getCost());
        paymentVO.setOrigin(paymentDTO.getOrigin());

        paymentAggregate.updatePayment(paymentVO);

        paymentRepository.updatePayment(paymentAggregate);
    }

    @Override
    public void deletePayment(PaymentDTO paymentDTO) {
        PaymentAggregate paymentAggregate = new PaymentAggregate();

        PaymentVO paymentVO = new PaymentVO();
        paymentVO.setId(paymentDTO.getId());
        paymentVO.setType(paymentDTO.getType());
        paymentVO.setCount(paymentDTO.getCount());
        paymentVO.setCost(paymentDTO.getCost());
        paymentVO.setOrigin(paymentDTO.getOrigin());

        paymentAggregate.deletePayment(paymentVO);

        paymentRepository.deletePayment(paymentAggregate);
    }

}
```

## PaymentVO
``` java
package com.samsungsds.msa.biz.payment.domain;

import lombok.Data;

@Data
public class PaymentVO {
    private long id;
    private String origin;
    private String type;
    private int count;
    private int cost;
}
```

## H2Repository
``` java
package com.samsungsds.msa.biz.payment.infrastructure;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface H2Repository extends JpaRepository<PaymentDVO, Long> {
}
```

## PaymentDVO
``` java
package com.samsungsds.msa.biz.payment.infrastructure;

import jakarta.persistence.*;
import lombok.Data;

@Entity
@Table(name="TB_PAYMENT")
@Data
public class PaymentDVO {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private long id;
    private String origin;
    private String type;
    private int count;
    private int cost;
}
```

## PaymentRepositoryImpl
``` java
package com.samsungsds.msa.biz.payment;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication(scanBasePackages = "com.samsungsds.msa")
public class HexagonalBizPaymentApplication {
    public static void main(String[] args){
        SpringApplication.run(HexagonalBizPaymentApplication.class, args);
    }
}
```

## HexagonalBizPaymentApplication
``` java
package com.samsungsds.msa.biz.payment;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication(scanBasePackages = "com.samsungsds.msa")
public class HexagonalBizPaymentApplication {
    public static void main(String[] args){
        SpringApplication.run(HexagonalBizPaymentApplication.class, args);
    }
}
```
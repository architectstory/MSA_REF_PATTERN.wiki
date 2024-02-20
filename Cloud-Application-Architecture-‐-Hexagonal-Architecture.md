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
``` java 
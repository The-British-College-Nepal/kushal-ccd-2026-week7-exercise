# Week 7 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `calculator-webservice` (`target/calculator-webservice-1.0.0.jar`) to **AWS Elastic Beanstalk (Corretto 21 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Kushal Timalsena
- **Student ID:** 7576188
- **AWS Region:** ap-southeast-2
- **Elastic Beanstalk URL:** http://java-calc-7576188-env.eba-emwutpde.ap-southeast-2.elasticbeanstalk.com
- **Info Endpoint Tested (`/api/info`):** http://java-calc-7576188-env.eba-emwutpde.ap-southeast-2.elasticbeanstalk.com/api/info -> `{"student":"Kushal Timalsena","service":"calculator-webservice"}`
- **Cleanup Confirmed (EB Environment Terminated):** Yes (terminated `java-calc-7576188-env` / `e-vcav9vpyu7` and deleted application `java-calc-7576188`)

## Reflection & Observations
1. **Why `application.properties` Sets `server.port=${PORT:5000}`:** On AWS Elastic Beanstalk Java SE / Corretto 21 on Amazon Linux 2023, the managed nginx reverse proxy forwards external port 80 HTTP traffic to port `5000` on localhost by default (or the `PORT` environment variable if customized). Using `${PORT:5000}` lets Spring Boot listen on `5000` automatically on Elastic Beanstalk without returning `502 Bad Gateway`, while still allowing port overrides locally.
2. **Live `CalculatorClient` Output Against AWS Elastic Beanstalk:**
   ```text
   Calling http://java-calc-7576188-env.eba-emwutpde.ap-southeast-2.elasticbeanstalk.com ...
   ADD [200] -> {"result":24.0,"operation":"add","a":20.0,"b":4.0}
   SUBTRACT [200] -> {"result":16.0,"operation":"subtract","a":20.0,"b":4.0}
   MULTIPLY [200] -> {"result":80.0,"operation":"multiply","a":20.0,"b":4.0}
   DIVIDE [200] -> {"result":5.0,"operation":"divide","a":20.0,"b":4.0}
   ```
   Additionally, `GET /` returned `{"status":"ok","service":"ccd-week7-calculator"}` (`HTTP 200`), and `GET /api/divide?a=20&b=0` returned `{"error":"Cannot divide by zero"}` (`HTTP 400`).
3. **SOAP/WSDL (Weeks 4 & 6) vs. REST/JSON (Week 7):** SOAP wraps every request and response in verbose XML envelopes requiring `SOAPAction` headers, WSDL service contracts, and proxy/channel factories (`ChannelFactory<IService1>`). REST over HTTP/JSON uses compact payloads (tens of bytes), standard HTTP verbs and status codes (`200`, `400`), and works natively with any browser, `curl`, Postman, or Java's built-in `java.net.http.HttpClient` with zero code generation.
4. **Packaging & Deployment Notes:** `mvn -f calculator-webservice/pom.xml clean package` ran via the official `maven:3.9-eclipse-temurin-21` container to produce the self-contained 19 MB Spring Boot fat JAR (`calculator-webservice-1.0.0.jar`), which deployed cleanly to `64bit Amazon Linux 2023 v4.14.9 running Corretto 21` and reached `Green (Ok)` health on the first launch.
5. **Preserving Free Tier Hours:** Terminating unused Elastic Beanstalk environments immediately stops the underlying `t3.micro` EC2 instance, releases its public IPv4 address and EBS volume, and prevents 24/7 idle consumption of Free Tier monthly compute hours.

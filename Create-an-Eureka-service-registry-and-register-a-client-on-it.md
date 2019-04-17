 
1. using Spring Initializr to generate a Maven project --> choose Cloud Discovery --> Eureka Server
2. add @EnableEurekaServer before the class
3. update resources.yml file:
_____eureka:_____
  _____client:_____
    _____service-url:_____
      _____defaultZone: http://localhost:8761/eureka/_____
    _____register-with-eureka: false_____
  _____server:_____
    _____enable-self-preservation: false_____
_____spring:_____
  _____application:_____
    _____name:eureka_____
_____server:_____
  _____port: 8761_____
_____management:_____
  _____context-path?/_____

4. run the application and go to localhost:8761, you will see the Spring Eureka registry is set up successfully.

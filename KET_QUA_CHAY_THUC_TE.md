# Kết quả Chạy Kiểm chứng Thực tế — Lab 7

## 1. Build & Unit Test với Maven (`sample-java-app`)
- Lệnh: `mvn clean test` & `mvn clean package`
- Kết quả Unit Test (`CalculatorTest`):
  ```
  Tests run: 6, Failures: 0, Errors: 0, Skipped: 0 — BUILD SUCCESS
  ```
- Kết quả chạy file `.jar` (`java -jar target/ci-demo-1.0.0-SNAPSHOT.jar`):
  ```
  === DevOps Lab 7 — CI Pipeline Demo ===
  Calculator is running...
  10 + 5 = 15
  10 - 5 = 5
  10 * 5 = 50
  10 / 5 = 2,0
  CI Pipeline integration successful!
  ```

## 2. Docker Compose Stack (`Jenkins + Nexus + SonarQube`)
- Lệnh: `docker compose up -d` & `docker ps`
  ```
  CONTAINER ID   IMAGE                       PORTS                                              NAMES
  d7ce419f7091   jenkins/jenkins:lts-jdk21   0.0.0.0:8080->8080/tcp, 0.0.0.0:50000->50000/tcp   lab7-jenkins
  91b7abed1867   sonatype/nexus3:latest      0.0.0.0:8081-8082->8081-8082/tcp                   lab7-nexus
  99cdb5ea00ed   sonarqube:lts-community     0.0.0.0:9000->9000/tcp                             lab7-sonarqube
  ```
- Trạng thái phản hồi HTTP:
  - **Jenkins** (`http://localhost:8080/login`): `HTTP 200` (đã khởi tạo `initialAdminPassword`)
  - **Nexus** (`http://localhost:8081/`): `HTTP 200` (đã khởi tạo `admin.password`)
  - **SonarQube** (`http://localhost:9000/api/system/status`): `{"version":"9.9.8.100196","status":"UP"}`
- Dọn dẹp: `docker compose down` thành công.

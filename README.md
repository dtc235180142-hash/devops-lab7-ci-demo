# Lab 7: Triển khai CI Pipeline với Jenkins, Maven, Nexus & SonarQube

- **Sinh viên:** Nguyễn Hồng Phúc (`DTC235180142`) — Lớp `KTPM.K22B`
- **Môn học:** Vận hành & Bảo trì Phần mềm (DevOps 2026)

## Cấu trúc thư mục
- `docker-compose.yml`: Khởi chạy Jenkins LTS JDK21 (`:8080`), Nexus 3 (`:8081`), SonarQube LTS (`:9000`)
- `Jenkinsfile`: Declarative CI Pipeline 6 stages (`Checkout` → `Build` → `Test` → `SonarQube Analysis` → `Package` → `Publish to Nexus`)
- `Jenkinsfile.basic`: Bản CI Pipeline 4 stages cơ bản
- `sample-java-app/`: Dự án Java 17 + Maven + JUnit 5 (`Calculator`, `Main`, `CalculatorTest` — 6/6 unit tests pass)
- `KET_QUA_CHAY_THUC_TE.md`: Log kết quả chạy thực tế trên máy
- `HUONG_DAN_THUC_HIEN_LAB7.md`: Hướng dẫn thao tác từng bước

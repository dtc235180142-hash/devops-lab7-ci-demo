# Hướng dẫn Thực hiện & Nộp bài Lab 7 (CI Pipeline)

Thư mục này đã chuẩn bị sẵn đầy đủ mã nguồn và cấu hình theo đúng `Lab7_HuongDan.md`:
- `docker-compose.yml` (Jenkins LTS JDK21 + Nexus 3 + SonarQube LTS Community)
- `Jenkinsfile` (6 stages: Checkout -> Build -> Test -> SonarQube Analysis -> Package -> Publish to Nexus)
- `Jenkinsfile.basic` (bản 4 stages cơ bản nếu muốn chạy thử trước)
- `sample-java-app/` (Maven project với `Calculator.java`, `Main.java`, `CalculatorTest.java` gồm 6 unit tests)

> **Lưu ý:** Trong `Jenkinsfile`, các lệnh `mvn ...` đều nằm trong `dir('sample-java-app') { ... }`, vì vậy khi push toàn bộ thư mục `Lab7_CI_Pipeline` lên GitHub (`devops-lab7-ci-demo`), ở Jenkins Job hãy đặt **Script Path** là `Jenkinsfile` (nằm ở root của repo). Nếu giáo viên chấm theo `Script Path: sample-java-app/Jenkinsfile`, có thể copy thêm file `Jenkinsfile` vào trong `sample-java-app/` (đã có ghi chú trong Bước 4.3).

## Các bước bạn cần chạy trên máy có Docker Desktop (RAM >= 8GB, Docker Memory >= 6GB)

1. **Khởi động Docker stack:**
   ```powershell
   cd C:\Users\ADMIN\.gemini\antigravity\scratch\Lab7_CI_Pipeline
   docker compose up -d
   docker ps
   ```
   *(Chụp ảnh `screenshots/01-docker-ps.png`)*

2. **Lấy mật khẩu ban đầu:**
   ```powershell
   docker exec lab7-jenkins cat /var/jenkins_home/secrets/initialAdminPassword
   docker exec lab7-nexus cat /nexus-data/admin.password
   ```

3. **Cấu hình Jenkins (`http://localhost:8080`):**
   - Nhập initial password -> **Install suggested plugins** -> Tạo user `admin` / `admin123`
   - **Manage Jenkins -> Plugins -> Available plugins**, cài:
     - `Pipeline: Stage View`
     - `SonarQube Scanner`
     - `Nexus Artifact Uploader`
     - `Config File Provider`
     - *(Tuỳ chọn)* `Blue Ocean`
   - **Manage Jenkins -> Tools**:
     - JDK: Name `JDK21`, `JAVA_HOME`: `/opt/java/openjdk`
     - Maven: Name `M3`, tích **Install automatically** (version `3.9.x`)
   *(Chụp ảnh `screenshots/02-jenkins-dashboard.png`)*

4. **Cấu hình Nexus (`http://localhost:8081`):**
   - Sign in `admin` + mật khẩu bước 2 -> đổi mật khẩu mới (vd `nexus123`) -> bật Anonymous access
   - **Settings -> Repositories -> Create repository -> maven2 (hosted)** -> Name: `maven-snapshots` -> Create

5. **Cấu hình SonarQube (`http://localhost:9000`):**
   - Đăng nhập `admin` / `admin` -> đổi mật khẩu mới
   - **My Account -> Security -> Generate Token** -> lưu token

6. **Thêm Credentials & Managed Config trong Jenkins:**
   - **Manage Jenkins -> Credentials -> System -> Global**:
     - Secret text: ID `sonarqube-token`, Secret = `<SONARQUBE_TOKEN>`
     - Username with password: ID `nexus-credentials`, Username = `admin`, Password = `<mật khẩu Nexus>`
   - **Manage Jenkins -> Configure System -> SonarQube servers**:
     - Name: `SonarQube`, Server URL: `http://lab7-sonarqube:9000`, Server authentication token: `sonarqube-token`
   - **Manage Jenkins -> Managed files -> Add a new Config -> Maven settings.xml**:
     - ID: `maven-settings-nexus`
     - Nội dung `<servers><server><id>nexus</id><username>${env.NEXUS_USERNAME}</username><password>${env.NEXUS_PASSWORD}</password></server></servers>`

7. **Push code lên GitHub & chạy Pipeline:**
   ```powershell
   cd C:\Users\ADMIN\.gemini\antigravity\scratch\Lab7_CI_Pipeline
   git init
   git add .
   git commit -m "Initial commit: Lab 7 CI Pipeline"
   git remote add origin https://github.com/<YOUR_USERNAME>/devops-lab7-ci-demo.git
   git branch -M main
   git push -u origin main
   ```
   - Jenkins -> **New Item** -> `DevOps-Lab7-CI-Pipeline` -> **Pipeline**
   - Definition: **Pipeline script from SCM** -> Git -> URL repo của bạn -> Branch: `*/main` -> Script Path: `Jenkinsfile` -> Save -> **Build Now**

8. **Kiểm tra & Chụp ảnh nộp bài vào thư mục `screenshots/`:**
   - `01-docker-ps.png`
   - `02-jenkins-dashboard.png`
   - `03-pipeline-stage-view.png` (6 stages xanh)
   - `04-console-output.png` (`Finished: SUCCESS`)
   - `05-test-results.png` (6/6 tests pass)
   - `06-artifacts.png` (`ci-demo-1.0.0-SNAPSHOT.jar`)
   - `07-nexus-artifact.png` (trên `http://localhost:8081` -> `maven-snapshots`)
   - `08-sonarqube-dashboard.png` (trên `http://localhost:9000` -> `devops-lab7`)

9. **Dọn dẹp sau khi chụp ảnh xong:**
   ```powershell
   docker compose down
   ```

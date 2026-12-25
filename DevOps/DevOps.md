# DevOps



# 概述



* DevOps 是软件开发人员(Dev)和IT运维技术人员(Ops)之间沟通合作的文化,运动或惯例,透过自动化软件交付和架构变更的流程,来使得构建,测试,发布软件能够更加地快捷,频繁和可靠



# 持续集成



* Continuous integration,简称 CI,指的是频繁地将代码集成到主干.持续集成的目的就是让产品可以快速迭代,同时还能保持高质量.它的核心措施是,代码集成到主干之前,必须通过自动化测试,只要有一个测试用例失败,就不能集成.通过持续集成, 团队可以快速的从一个功能到另一个功能,敏捷软件开发很大一部分都要归功于持续集成  



## 执行流程



![](img/001.png)



* 研发工程师将测试验收后的源码上传到GitLab,并创建新的版本分支
* 在GitLab创建新的版本分支后,研发工程师还需要创建 Dockerfile 来构建Docker镜像,之后将Dockerfile也上传到该分支
* 在GitLab中新版本源码与Dockerfile都已上传,开始Jenkins的自动化脚本完成镜像的自动化构建与仓库推送,这个自动化脚本包含3个步骤:
  * 拉取最新源码到Jenkins服务器,利用服务器上的Maven自动完成编译,测试,打包的过程
  * 拉取最新版本Dockerfile到Jenkins服务器,利用Docker完成镜像构建工作,在构建过程中需要将上一步生成的 Jar 文件包含在内,在容器创建时自动执行这个 Jar 文件
  * 镜像生成后,通过Jenkins服务器上的Docker将新版本镜像推送到Docket镜像私有仓库,此时软件工程师的任务已完成

* 在上线日运维接入 Kubernetes 管理端,发起 Deploy 部署,此时生产环境的 K8S 节点会从Docker私有仓库抽取最新版本的应用镜像,并在服务器上自动创建容器.在校验无误后,本次上线宣告成功
* 真实环境过程复杂得多,还要考虑多种异常因素,例如:
  * 源码编译,打包时产生异常的快速应对机制
  * 上线失败如何快速应用回滚
  * 镜像构建失败的异常跟踪与补救措施



# 集成部署



* Docker 与 Docker Compose : 容器
* Gitea 或 GitLab : 代码管理
* Jenkins 或 GitLab Runner : 程序发布执行
* Harbor 或私有 Registry : docker私有镜像仓库
* SonarQube : 代码质量检查,坏味道、漏洞、重复代码、测试覆盖率
  * OWASP Dependency-Check、Trivy: 依赖漏洞扫描
  * Trivy、Harbor 内置扫描: 镜像系统包和应用依赖漏洞
  * Gitleaks: 密钥扫描,防止密码、Token、私钥提交到仓库
  * Falco、Kube-bench: 容器安全,运行时异常和 CIS 基线检查
  * Vault、Kubernetes Secrets: 权限控制,管理数据库密码、仓库凭证和 API Token
* Nexus 3: Maven依赖仓库
* Prometheus、Grafana : 程序监控
  * Node Exporter：主机 CPU、内存、磁盘、网络
  * cAdvisor：容器指标
  * Grafana：可视化看板
  * Alertmanager：告警分组、静默和路由
  * 监控指标
    * CPU、内存、磁盘、网络
    * 容器重启次数
    * 接口 QPS、延迟、错误率
    * JVM 堆内存、GC、线程数
    * 数据库连接数、慢查询、锁等待
    * 磁盘剩余空间和证书有效期
* Kubernetes 或 GitOps : 集群
  * 使用 Helm 管理部署
  * 引入 Argo CD 或 Flux
  * 配置多环境、审批、灰度和滚动发布
  * 完善权限、审计和密钥管理



## Docker



* `mkdir -p /data/docker`
* docker,docker-compose安装

```shell
curl -fsSL https://get.docker.com | sh
systemctl enable --now docker

docker --version
docker compose version
```

* 国内镜像配置: `vi /etc/docker/daemon.json`, 根据实际情况修改

```json
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://docker.1ms.run",
    "https://docker.1panel.live"
  ],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  },
  "data-root": "/data/docker"
}
```

* 开机自启

```shell
systemctl daemon-reload
systemctl restart docker
```

* 其他命令查看Docker.md



## Jenkins



* `mkdir -p /data/docker/jenkins/{data,log,config}`

* `vi /data/docker/jenkins/docker-compose.yml`

```yaml
services:
  jenkins:
    image: jenkins/jenkins:lts-jdk17
    container_name: jenkins
    restart: unless-stopped
    ports:
      - "8080:8080"
      - "50000:50000"
    environment:
      - TZ=Asia/Shanghai
      - JAVA_OPTS=-Duser.timezone=Asia/Shanghai -Xmx2g
    volumes:
      - /data/docker/jenkins/data:/var/jenkins_home
      - /data/docker/jenkins/log:/var/log/jenkins
      - /data/docker/jenkins/docker.sock:/var/run/docker.sock
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    user: root
    healthcheck:
      test: ["CMD", "curl", "-f", "http://127.0.0.1:8080/login"]
      interval: 30s
      timeout: 10s
      retries: 3
```

* `docker compose -f /data/docker/jenkins/docker-compose.yml up -d`: 启动jenkins服务
* `docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword`: 查看Jenkins初始化密码,登录Web控制台时使用
* 插件安装:
  - Git 插件
  - Pipeline
  - Docker Pipeline
  - SonarQube Scanner
  - Kubernetes 插件
  - Credentials Binding
  - 对应代码仓库的 Webhook 插件
* Jenkins代码示例

```groovy
pipeline {
    agent any

    environment {
        REGISTRY = 'harbor.example.com'
        IMAGE_NAME = 'app/demo-service'
        IMAGE_TAG = "${BUILD_NUMBER}-${GIT_COMMIT.take(7)}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                sh 'mvn clean verify'
            }
        }

        stage('SonarQube') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn sonar:sonar'
                }
            }
        }

        stage('Build Image') {
            steps {
                sh """
                docker build -t ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} .
                """
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'harbor-credentials',
                        usernameVariable: 'HARBOR_USER',
                        passwordVariable: 'HARBOR_PASSWORD'
                    )
                ]) {
                    sh """
                    echo $HARBOR_PASSWORD | docker login $REGISTRY -u $HARBOR_USER --password-stdin
                    docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                    """
                }
            }
        }

        stage('Deploy') {
            steps {
                sh "docker compose -f /opt/app/docker-compose.yml up -d"
            }
        }
    }
}
```



## Gitlab



* `mkdir -p /data/docker/gitlab/{data,log,config}`

* `vi /data/docker/gitlab/docker-compose.yml`

```yaml
services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab
    restart: unless-stopped
    hostname: gitlab.example.com
    ports:
      # Web界面
      - "8081:80"
      - "8443:443"
      - "2222:22"
    environment:
      TZ: Asia/Shanghai
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://gitlab.example.com:8081'
        gitlab_rails['time_zone'] = 'Asia/Shanghai'

        # SSH 端口映射
        gitlab_rails['gitlab_shell_ssh_port'] = 2222

        # 可选：关闭注册，避免外部用户随意注册
        gitlab_rails['gitlab_signup_enabled'] = false

        # 可选：邮件配置，按需修改
        # gitlab_rails['smtp_enable'] = true
        # gitlab_rails['smtp_address'] = 'smtp.example.com'
        # gitlab_rails['smtp_port'] = 465
        # gitlab_rails['smtp_user_name'] = 'noreply@example.com'
        # gitlab_rails['smtp_password'] = 'your-smtp-password'
        # gitlab_rails['smtp_domain'] = 'example.com'
        # gitlab_rails['smtp_authentication'] = 'login'
        # gitlab_rails['smtp_enable_starttls_auto'] = true

        # 可选：调整 Puma 并发，内存不足时降低
        puma['worker_processes'] = 2
        puma['min_threads'] = 4
        puma['max_threads'] = 8

        # 可选：调整 PostgreSQL
        postgresql['shared_buffers'] = '256MB'
    volumes:
      - /data/docker/gitlab/config:/etc/gitlab
      - /data/docker/gitlab/data:/var/opt/gitlab
      - /data/docker/gitlab/log:/var/log/gitlab
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    shm_size: "256m"
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://127.0.0.1:80/-/health"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 120s

```

* `docker compose -f /data/docker/gitlab/docker-compose.yml up -d`: 启动服务
* `cat /data/docker/gitlab/config/initial_root_password`: gitlab 首次启动后,会生成 `root` 用户的初始密码
* `docker exec -it gitlab gitlab-rake gitlab:reset-password`: 如果初始密码找不到,可以使用该命令重置密码
* `docker exec -it gitlab gitlab-backup create`: 内置备份命令,文件会生成在`/data/docker/gitlab/data/backups`中,可使用定时任务进行冷备



### Jenkins中使用



* Jenkins 中安装插件：

  - GitLab Plugin
  - Pipeline
  - Pipeline: Groovy
  - Docker Pipeline
  - SonarQube Scanner
  - Credentials Binding
  - SSH Agent
  - Maven Integration

* Jenkins配置 GitLab 连接: Manage Jenkins → System → GitLab

* 添加 GitLab 地址：`http://gitlab.example.com:8081`

* 凭证类型选择：`GitLab API token`

* 在 GitLab 中创建 Access Token：User Settings → Access Tokens

  * 权限建议：
    * `api`
    * `read_repository`
    * `write_repository`

* 将 Token 填入 Jenkins Credentials

  

### 配置 Jenkins Webhook



* 在 Jenkins 任务中选择: `Build Triggers → Build when a change is pushed to GitLab`
* Jenkins 会生成 Webhook 地址,格式通常为: `http://Jenkins地址:8080/gitlab-webhook/post`
* 在 GitLab 项目中进入: `Settings → Webhooks`,填写如下信息:

```
URL：http://Jenkins地址:8080/gitlab-webhook/post
Secret token：Jenkins 中生成的 Secret
```

* 触发事件建议勾选：

  - Push events

  - Merge request events

  - Tag push events

* 测试 Webhook: `GitLab → Webhooks → Test → Push events`



### Jenkins 凭证配置



* Jenkins 中进入: `Manage Jenkins → Credentials → System → Global credentials`
* 建议创建以下凭证：

| 凭证 ID                       | 类型                          | 用途                |
| :---------------------------- | :---------------------------- | :------------------ |
| `gitlab-token`                | GitLab API Token              | Jenkins 访问 GitLab |
| `harbor-credentials`          | Username/Password             | 推送 Harbor 镜像    |
| `nexus-credentials`           | Username/Password             | 上传 Maven 制品     |
| `sonar-token`                 | Secret text                   | SonarQube 分析认证  |
| `ssh-deploy-key`              | SSH Username with private key | 远程部署            |
| `docker-registry-credentials` | Username/Password             | 拉取私有镜像        |



## Nexus



* 如果没有自己的jar包上传,可不装
* `mkdir -p /data/docker/nexus/{data,log,config}`
* `vi /data/docker/nexus/docker-compose.yml`

```yaml
services:
  nexus:
    image: sonatype/nexus3:latest
    container_name: nexus
    restart: unless-stopped
    ports:
      - "8081:8081"
    environment:
      - TZ=Asia/Shanghai
      - INSTALL4J_ADD_VM_PARAMS=-Xms1g -Xmx2g -Djava.util.prefs.userRoot=/nexus-data/.java
    volumes:
      - /data/docker/nexus/data:/nexus-data
      - /data/docker/nexus/log:/nexus-data/log
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    user: root
    healthcheck:
      test: ["CMD", "curl", "-f", "http://127.0.0.1:8081/service/rest/v1/status"]
      interval: 30s
      timeout: 10s
      retries: 3

```

* `docker compose -f /data/docker/nexus/docker-compose.yml up -d`: 启动jenkins服务
* `cat /data/docker/nexus/data/admin.password`: 查看nexus初始化密码,登录Web控制台时使用



## Nginx



* `mkdir -p /data/docker/nginx/{data,log,config}`

* `vi /data/docker/nginx/docker-compose.yml`

```yaml
services:
  nginx:
    image: nginx:1.27-alpine
    container_name: nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - /data/docker/nginx/config/nginx.conf:/etc/nginx/nginx.conf:ro
      - /data/docker/nginx/config/conf.d:/etc/nginx/conf.d:ro
      - /data/docker/nginx/data/cert:/etc/nginx/cert:ro
      - /data/docker/nginx/log:/var/log/nginx
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
```

* `docker compose -f /data/docker/nginx/docker-compose.yml up -d`: 启动服务



## Harbor



* 如果没有自己的镜像仓库,可不装
* `mkdir -p /data/docker/harbor/{data,log,config}`
* Harbor 官方推荐使用自己的安装脚本和 `harbor.yml`,不建议直接用一个简单 Compose 替代完整安装

```shell
cd /data/docker/harbor
### 根据实际版本下载
wget https://github.com/goharbor/harbor/releases/download/v2.12.0/harbor-offline-installer-v2.12.0.tgz
tar -zxvf harbor-offline-installer-v2.12.0.tgz
```



## Sonarqube



* 可选装
* `mkdir -p /data/docker/sonarqube/{data,log,config}`

* `vi /data/docker/sonarqube/docker-compose.yml`

```yaml
services:
  sonarqube:
    image: sonarqube:lts-community
    container_name: sonarqube
    restart: unless-stopped
    ports:
      - "9000:9000"
    environment:
      - TZ=Asia/Shanghai
      - SONAR_JAVA_OPTS=-Xmx2g -Xms2g
    volumes:
      - /data/docker/sonarqube/data:/opt/sonarqube/data
      - /data/docker/sonarqube/log:/opt/sonarqube/logs
      - /data/docker/sonarqube/config:/opt/sonarqube/conf
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    healthcheck:
      test: ["CMD", "curl", "-f", "http://127.0.0.1:9000/api/system/status"]
      interval: 30s
      timeout: 10s
      retries: 3
```

* `docker compose -f /data/docker/sonarqube/docker-compose.yml up -d`
* SonarQube 对宿主机内核参数有要求,建议执行:

```shell
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```

* SonarQube 质量门禁建议设置为:
  - 新增代码严重问题为 0
  - 新增代码覆盖率达到团队阈值
  - 不允许新增高危漏洞
  - 重复率不超过团队设定值



## Prometheus



* 若无需监控,可不装
* `mkdir -p /data/docker/prometheus/{data,log,config}`
* `/data/docker/prometheus/config/prometheus.yml`: 先创建配置文件

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: node-exporter
    static_configs:
      - targets: ["host.docker.internal:9100"]

```

* `/data/docker/prometheus/docker-compose.yml`

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - /data/docker/prometheus/config/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - /data/docker/prometheus/data:/prometheus
      - /data/docker/prometheus/log:/var/log/prometheus
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    extra_hosts:
      - "host.docker.internal:host-gateway"
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
      - "--web.console.libraries=/usr/share/prometheus/console_libraries"
      - "--web.console.templates=/usr/share/prometheus/consoles"
      - "--storage.tsdb.retention.time=30d"

```

* `docker compose -f /data/docker/prometheus/docker-compose.yml up -d`



## Grafana



* `mkdir -p /data/docker/grafana/{data,log,config}`

* `/data/docker/grafana/docker-compose.yml`

```yaml
services:
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3001:3000"
    environment:
      - TZ=Asia/Shanghai
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=ChangeMe_123456
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - /data/docker/grafana/data:/var/lib/grafana
      - /data/docker/grafana/log:/var/log/grafana
      - /data/docker/grafana/config:/etc/grafana
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    user: "472"
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3

```

* `docker compose -f /data/docker/grafana/docker-compose.yml up -d`
* `sudo chown -R 472:472 /data/docker/grafana/data`



## Loki



* `mkdir -p /data/docker/loki/{data,log,config}`

* `/data/docker/loki/config/loki.yml`: 配置文件

```yaml
auth_enabled: false

server:
  http_listen_port: 3100
  grpc_listen_port: 9096

common:
  instance_addr: 127.0.0.1
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h

limits_config:
  retention_period: 30d
  reject_old_samples: true
  reject_old_samples_max_age: 168h

compactor:
  working_directory: /loki/compactor
  ring:
    kvstore:
      store: inmemory

```

* `vi /data/docker/loki/docker-compose.yml`

```yaml
services:
  loki:
    image: grafana/loki:3.2.1
    container_name: loki
    restart: unless-stopped
    ports:
      - "3100:3100"
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - /data/docker/loki/config/loki.yml:/etc/loki/local-config.yaml:ro
      - /data/docker/loki/data:/loki
      - /data/docker/loki/log:/var/log/loki
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    command: -config.file=/etc/loki/local-config.yaml
```

* `docker compose -f /data/docker/loki/docker-compose.yml up -d`



# End


# Capstone-Project-Edureka-PGD Wiki  
![image](https://github.com/user-attachments/assets/c1164051-d5e2-4f70-a27b-a55a4d694e9b)
- To trigger the Jenkins jobs automatically after pushing a commit to this repository, the webhook trigger mechanism has been used to provide a faster mechanism to pull the code from GitHub.
- In the Jenkins pipeline, first two steps have been used to verify the installation.
  ```groovy
  stages {
    stage('check ansible') {
        steps {
            script {
              sh 'ansible --version'
            }
        }
    }
    stage('check maven') {
        steps {
            script {
                sh 'mvn --version'
            }
        }
    }
    ```
- To configure Ansible and Maven following steps have been followed in Jenkins;
- #### Ansible Configuration - Jenkins
- To install the ansible in Jenkins server install the ansible plugin from available plugins.
- Then go to tools and configure the Ansible installation with Add Installer -> Run Shell Command.
- To install the Ansible from here pipx command can be used, for that pipx should be installed using `apt-get install -y pipx`.
- The pipx installation part is done using the userdata script in terraform IaC.
- The  `Command` and `Tool Home` sections should be configured as below in the installed Ansible plugin in Jenkins.  
  ![image](https://github.com/user-attachments/assets/93c87604-f25a-4ef7-968e-66c2d9b2624c)

- #### Maven Configuration - Jenkins
- To install the `maven` on the Jenkins server install the required maven version from Manage Jenkins -> Tools -> Maven as below.
  ![image](https://github.com/user-attachments/assets/bf3ca8bb-0b9e-4c85-b811-5ff56c289aa7)

- When adding the installer `Install from Apache` should be selected. Then required Apache version should be selected.
- #### Jenkins Pipeline
- After testing the Maven and Ansible installation on the Jenkins pipeline build the project artifact using the following stage.
  ```groovy
    stage('build maven project artifact') {
        steps {
            script{
                sh 'mvn clean install'
            }
        }
    }
  ```
- Then run the test cases after building the project using the following stage.
  ```groovy
    stage('run maven project tests') {
        steps {
            script {
                sh 'mvn test'
            }
        }
    }
  ```
- After testing has been done docker image has been built using the following stage.
  ```groovy
    stage('build docker image from artifact') {
        steps {
            script {
                sh 'docker build -t $IMAGE_NAME:$BUILD_NUMBER .'
            }
        }
    }
  ```
- Then this image was pushed to DockerHub using ansible.
- When pushing the docker image to DockerHub, a personal access token is generated to access my docker account, and the username, and this token value is encrypted inside secrets.yaml file using the following ansible-vault command.
  ```bash
  ansible-vault encrypt secrets.yaml --valut-password-file vault_pass.txt
  ```
- The password used to encrypt this is saved as Jenkins global variable as a secret text and it was imported into Jenkinsfile as environment variable.
  ```groovy
  environment {
      ANSIBLE_VAULT_PASSWORD = credentials('ANSIBLE_VAULT_PASSWORD')
  }
  ```
- This stored value has been used in the Jenkinsfile stage which push the build docker image to dockerhub.
  ```groovy
    stage('push docker image to dockerhub using ansible') {
        steps {
            script {
                sh '''
                    echo "\$ANSIBLE_VAULT_PASSWORD" > vault-passwd.txt
                    ansible-playbook ansible-docker-deployment.yaml --vault-password-file vault-passwd.txt
                    rm -f vault-passwd.txt
                '''
            }
        }
    }
  ```
- The ansible script to push the docker image to DockerHub is looked as follows.
  ```yaml
  ---
  - name: Build and Push Docker Image to DockerHub
    hosts: localhost
    vars:
      docker_image_name: "xyz-repo-application"
      docker_image_tag: "{{ lookup('env', 'BUILD_NUMBER') }}"
    vars_files:
      - secrets.yaml

    tasks:
      - name: Log in to dockerhub
        command: docker login --username {{ docker_hub_username }} --password {{ docker_hub_password }}

      - name: Tag the docker image for dockerhub
        command: >
          docker tag {{ docker_image_name }}:{{ docker_image_tag }} 
          {{ docker_hub_username }}/{{ docker_image_name }}:{{ docker_image_tag }}

      - name: Push the docker image to dockerhub
        command: docker push {{ docker_hub_username }}/{{ docker_image_name }}:{{ docker_image_tag }}
    ```
- In this file, I first log in to the DockerHub using the stored secrets values inside the `secrets.yaml` file.``
- Then the build docker image has been tagged with `{{ docker_hub_username }}/{{ docker_image_name }}:{{ docker_image_tag }}`
- After that, the image is pushed to the DockerHub using that updated image.
- In the `deploy the application to Kubernetes cluster using Ansible` stage the docker image in DockerHub has been used to deploy the Kubernetes cluster. Here, the `BUILD_NUMBER` environment variable of Jenkins has been used to pull the docker image related to the current Jenkins build.
  ```groovy
    stage('deploy the application to kubernetes cluster using ansible') {
        steps {
            script {
                sh '''
                    awk -v buildnumber=$BUILD_NUMBER '{gsub(/BUILD_NUMBER/, buildnumber)}1' deployment.yaml > deployment.temp.yaml
                    mv deployment.temp.yaml deployment.yaml
                    ansible-playbook ansible-k8s-deployment.yaml
                '''
            }
        }
    }
  ```
- The `ansible-k8s-deployment.yaml` file looks as below;
  ```yaml
  ---
  - name: Deploy xyz-application to k8s cluster
    hosts: k8s
    remote_user: ubuntu
    tasks:
    - name: copy deployment.yaml file to k8s master node
      copy:
        src: deployment.yaml
        dest: /home/ubuntu/deployment-xyz-application.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: apply deployment.yaml
      command: kubectl apply -f /home/ubuntu/deployment-xyz-application.yaml
    - name: Copy service.yaml file to target machine
      copy:
        src: service.yaml
        dest: /home/ubuntu/service-xyz-application.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: check namespace monitoring
      command: kubectl get namespace monitoring -o custom-columns=NAME:.metadata.name --no-headers
      register: namespace_check
      ignore_errors: yes
    - name: create namespace monitoring
      command: kubectl create namespace monitroing
      when: namespace_check.rc != 0
    - name: check cluster role prometheus
      command: kubectl get clusterrole prometheus -o custom-columns=NAME:.metadata.name --no-headers
      register: cluster_role_check
      ignore_errors: yes
    - name: copy clusterRole.yaml file to k8s master node
      copy: 
        src: clusterRole.yaml
        dest: /home/ubuntu/clusterRole.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
      when: cluster_role_check.rc != 0
    - name: create clusterRole in k8s master node
      command: kubectl create -f /home/ubuntu/clusterRole.yaml
      when: cluster_role_check.rc != 0
    - name: copy prometheus config map to k8s master node
      copy:
        src: config-map.yaml
        dest: /home/ubuntu/config-map-promethues.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: create prometheus configmap on monitoring namespace
      command: kubectl apply -f /home/ubuntu/config-map-promethues.yaml
    - name: copy prometheus deployment
      copy:
        src: prometheus-deployment.yaml
        dest: /home/ubuntu/prometheus-deployment.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: apply prometheus deployment
      command: kubectl apply -f /home/ubuntu/prometheus-deployment.yaml --namespace=monitoring
    - name: copy prometheus-service.yaml
      copy:
        src: prometheus-service.yaml
        dest: /home/ubuntu/prometheus-service.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: apply prometheus service
      command: kubectl apply -f prometheus-service.yaml --namespace=monitoring
    - name: copy /home/ubuntu/grafana-datasource-config.yaml
      copy:
        src: grafana-datasource-config.yaml
        dest: /home/ubuntu/grafana-datasource-config.yaml --namespace=monitoring
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: copy grafana-deployment.yaml
      copy:
        src: grafana-deployment.yaml
        dest: /home/ubuntu/grafana-deployment.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: apply grafana deployment.yaml
      command: kubectl apply -f /home/ubuntu/grafana-deployment.yaml --namespace=monitoring
    - name: copy grafana-service.yaml
      copy:
        src: grafana-service.yaml
        dest: /home/ubuntu/grafana-service.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: apply grafana-service.yaml
      command: kubectl apply -f /home/ubuntu/grafana-service.yaml --namespace=monitoring
  ```
- This file is used to deploy the following `deployments` and `services` inside the Kubernetes cluster.
	- **Deployments:**
		- xyz-application
		- prometheus
		- grafana
	- **Services:**
		- xyz service
		- prometheus service
		- grafana service

- #### XYZ Application Deployment - k8s
  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: xyz-application-deployment
    labels:
      app: xyz-service
  spec:
    replicas: 5
    selector:
      matchLabels:
        app: xyz-service
    template:
      metadata:
        labels:
          app: xyz-service
        annotations:
          prometheus.io/scrape: "true"
          prometheus.io/path: "/metrics"
          prometheus.io/port: "8081"
      spec:
        containers:
          - name: xyz-application-service-container
            image: kkpdealwis93/xyz-repo-application:BUILD_NUMBER
            ports:
              - containerPort: 8080
          - name: advisor
            image: gcr.io/cadvisor/cadvisor:latest
            ports:
              - containerPort: 8081
            args:
              - "--port=8081" # Set cAdvisor to listen on port 8081
              - "--containerd=/run/containerd/containerd.sock" # Path to containerd runtime
              - "--docker_only=false"
              - "--enable_metrics=cpu,memory" # Collect only CPU and memory metrics
            volumeMounts:
              - name: contained
                mountPath: /run/containerd/containerd.sock
                readOnly: true
        volumes:
          - name: contained
            hostPath:
              path: /run/containerd/containerd.sock
              type: Socket
  ```
	- In this deployment file, a sidecar cadvisor container is used to gather XYZ application container metrics and Prometheus will use this advisor to collect system-level metrics from the host where the application container runs.
	- To allow cAdvisor to access the containerd socket `mountPath: /run/containerd/cotainerd.sock` volume mount has been done with read-only state.

#### Prometheus Deployment to Monitor Nodes - k8s
- Prometheus is a high-scalable open-source monitoring framework. To configure Prometheus to gather metrics about the k8s cluster nodes following steps have been followed in the k8s cluster.
  - Create monitoring namespace:
      The monitoring namespace validation and creation is done using the following step in `ansible-k8s-deployment.yaml` file.
      ```yaml
      - name: check namespace monitoring
        command: kubectl get namespace monitoring -o custom-columns=NAME:.metadata.name --no-headers
        register: namespace_check
        ignore_errors: yes
   
      - name: create namespace monitoring
        command: kubectl create namespace monitoring
        when: namespace_check.rc != 0
      ```
  - Create a cluster role:  
    - The `ClusterRole` named Prometheus grants (get, list, watch) access to key resources (pods, nodes, services, endpoints, ingresses) and the `/metrics` URL should be created and this role binds to the default service account in the `monitoring` namespace, allowing Prometheus to use these permissions to discover and scrape metrics from the Kubernetes cluster.
    ```yaml
    ---
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRole
    metadata:
      name: prometheus
    rules:
    - apiGroups: [""]
      resources:
      - nodes
      - nodes/proxy
      - services
      - endpoints
      - pods
      verbs: ["get", "list", "watch"]
    - apiGroups:
      - extensions
      resources:
      - ingresses
      verbs: ["get", "list", "watch"]
    - nonResourceURLs: ["/metrics"]
      verbs: ["get"]
    ---
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRoleBinding
    metadata:
      name: prometheus
    roleRef:
      apiGroup: rbac.authorization.k8s.io
      kind: ClusterRole
      name: prometheus
    subjects:
    - kind: ServiceAccount
      name: default
      namespace: monitoring
    ```
    - To create this role using Ansible below steps in the `ansible-k8s-deployment.yaml` will be used.
    ```yaml
    - name: copy clusterRole.yaml file to k8s master node
      copy: 
        src: clusterRole.yaml
        dest: /home/ubuntu/clusterRole.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
      when: cluster_role_check.rc != 0
    - name: create clusterRole in k8s master node
      command: kubectl create -f /home/ubuntu/clusterRole.yaml
      when: cluster_role_check.rc != 0
    ```
  - Create ConfigMap:
    - Using this ConfigMap Prometheus configs can be externalized to a Kubernetes config map, you don't have to build the Prometheus image whenever you need to add or remove a configuration. You need to update the config map and restart the Prometheus pods to apply the new configuration.  
    ```yaml
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: prometheus-server-conf
      labels:
        name: prometheus-server-conf
      namespace: monitoring
    data:
      prometheus.rules: |-
        groups:
        - name: devopscube demo alert
          rules:
          - alert: High Pod Memory
            expr: sum(container_memory_usage_bytes) > 1
            for: 1m
            labels:
              severity: slack
            annotations:
              summary: High Memory Usage
      prometheus.yml: |-
        global:
          scrape_interval: 5s
          evaluation_interval: 5s
        rule_files:
          - /etc/prometheus/prometheus.rules
        alerting:
          alertmanagers:
          - scheme: HTTP
            static_configs:
            - targets:
              - "alertmanager.monitoring.svc:9093"
        scrape_configs:
          - job_name: 'node-exporter'
            kubernetes_sd_configs:
              - role: endpoints
            relabel_configs:
            - source_labels: [__meta_kubernetes_endpoints_name]
              regex: 'node-exporter'
              action: keep
          - job_name: 'kubernetes-apiservers'
            kubernetes_sd_configs:
            - role: endpoints
            scheme: https
            tls_config:
              ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
            bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
            relabel_configs:
            - source_labels: [__meta_kubernetes_namespace, __meta_kubernetes_service_name, __meta_kubernetes_endpoint_port_name]
              action: keep
              regex: default;kubernetes;https
          - job_name: 'kubernetes-nodes'
            scheme: https
            tls_config:
              ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
            bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
            kubernetes_sd_configs:
            - role: node
            relabel_configs:
            - action: labelmap
              regex: __meta_kubernetes_node_label_(.+)
            - target_label: __address__
              replacement: kubernetes.default.svc:443
            - source_labels: [__meta_kubernetes_node_name]
              regex: (.+)
              target_label: __metrics_path__
              replacement: /api/v1/nodes/${1}/proxy/metrics
          - job_name: 'kubernetes-pods'
            kubernetes_sd_configs:
            - role: pod
            relabel_configs:
            - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
              action: keep
              regex: true
            - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
              action: replace
              target_label: __metrics_path__
              regex: (.+)
            - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
              action: replace
              regex: ([^:]+)(?::\d+)?;(\d+)
              replacement: $1:$2
              target_label: __address__
            - action: labelmap
              regex: __meta_kubernetes_pod_label_(.+)
            - source_labels: [__meta_kubernetes_namespace]
              action: replace
              target_label: kubernetes_namespace
            - source_labels: [__meta_kubernetes_pod_name]
              action: replace
              target_label: kubernetes_pod_name
          - job_name: 'kube-state-metrics'
            static_configs:
              - targets: ['kube-state-metrics.kube-system.svc.cluster.local:8080']
          - job_name: 'kubernetes-cadvisor'
            scheme: https
            tls_config:
              ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
            bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
            kubernetes_sd_configs:
            - role: node
            relabel_configs:
            - action: labelmap
              regex: __meta_kubernetes_node_label_(.+)
            - target_label: __address__
              replacement: kubernetes.default.svc:443
            - source_labels: [__meta_kubernetes_node_name]
              regex: (.+)
              target_label: __metrics_path__
              replacement: /api/v1/nodes/${1}/proxy/metrics/cadvisor
          - job_name: 'kubernetes-service-endpoints'
            kubernetes_sd_configs:
            - role: endpoints
            relabel_configs:
            - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scrape]
              action: keep
              regex: true
            - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scheme]
              action: replace
              target_label: __scheme__
              regex: (https?)
            - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_path]
              action: replace
              target_label: __metrics_path__
              regex: (.+)
            - source_labels: [__address__, __meta_kubernetes_service_annotation_prometheus_io_port]
              action: replace
              target_label: __address__
              regex: ([^:]+)(?::\d+)?;(\d+)
              replacement: $1:$2
            - action: labelmap
              regex: __meta_kubernetes_service_label_(.+)
            - source_labels: [__meta_kubernetes_namespace]
              action: replace
              target_label: kubernetes_namespace
            - source_labels: [__meta_kubernetes_service_name]
              action: replace
              target_label: kubernetes_name
          - job_name: 'xyz-service'
            kubernetes_sd_configs:
            - role: pod
            relabel_configs:
            - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
              action: keep
              regex: true
            - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
              action: replace
              target_label: __metrics_path__
              regex: (.+)
            - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
              action: replace
              regex: ([^:]+)(?::\d+)?;(\d+)
              replacement: $1:$2
              target_label: __address__
            - action: labelmap
              regex: __meta_kubernetes_pod_label_(.+)
            - source_labels: [__meta_kubernetes_namespace]
              action: keep
              regex: default  # Specify the 'default' namespace here
            - source_labels: [__meta_kubernetes_pod_name]
              action: replace
              target_label: kubernetes_pod_name
    ```
    - To create this configMap using `ansible-k8s-deployment.yaml` following steps will be used.  
    ```yaml
    - name: copy prometheus config map to k8s master node
      copy:
        src: config-map.yaml
        dest: /home/ubuntu/config-map-promethues.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: create prometheus configmap on monitoring namespace
      command: kubectl apply -f /home/ubuntu/config-map-promethues.yaml
    ```  
  - Create Prometheus Deployment:
    - This deployment used the latest official Prometheus image from the docker hub to create a deployment from Prometheus.  
    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: prometheus-deployment
      namespace: monitoring
      labels:
        app: prometheus-server
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: prometheus-server
      template:
        metadata:
          labels:
            app: prometheus-server
        spec:
          containers:
            - name: prometheus
              image: prom/prometheus
              args:
                - "--storage.tsdb.retention.time=12h"
                - "--config.file=/etc/prometheus/prometheus.yml"
                - "--storage.tsdb.path=/prometheus/"
              ports:
                - containerPort: 9090
              resources:
                requests:
                  cpu: 500m
                  memory: 500M
                limits:
                  cpu: 1
                  memory: 1Gi
              volumeMounts:
                - name: prometheus-config-volume
                  mountPath: /etc/prometheus/
                - name: prometheus-storage-volume
                  mountPath: /prometheus/
          volumes:
            - name: prometheus-config-volume
              configMap:
                defaultMode: 420
                name: prometheus-server-conf
  
            - name: prometheus-storage-volume
              emptyDir: {}
    ```
    - To create this deployment following steps in `ansible-k8s-deployment.yaml` have been used.  
    ```yaml
    - name: copy prometheus deployment
      copy:
        src: prometheus-deployment.yaml
        dest: /home/ubuntu/prometheus-deployment.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: apply prometheus deployment
      command: kubectl apply -f /home/ubuntu/prometheus-deployment.yaml --namespace=monitoring
    ```  
  - Create Prometheus Service:
    - To access the Prometheus service using worker node IP NodePort mode service has been configured using the following `prometheus-service.yaml` file.
    ```yaml
    apiVersion: v1
    kind: Service
    metadata:
      name: prometheus-service
      namespace: monitoring
      annotations:
        prometheus.io/scrape: 'true'
        prometheus.io/port:   '9090'
    spec:
      selector:
        app: prometheus-server
      type: NodePort
      ports:
      - port: 9090
        targetPort: 9090
        nodePort: 30001
    ```
    - This Prometheus service can be accessed using the public IP address of the worker node and port 30001.
      ```bash
      curl http://<public-ip>:30001 -L
      ```     
      ![image](https://github.com/user-attachments/assets/3f653dad-b123-4ab2-a647-e52888b84ea3)

    - Using Prometheus query expression search we can filter the required metrics values as below.  
    ![image](https://github.com/user-attachments/assets/17383df7-e707-45f3-92aa-d10cd6893fdd)


#### Grafana Dashboard Deployment to Create Monitoring Graphs - k8s
- Grafana is an open-source lightweight dashboard tool.
  - Create ConfigMap:
    - This config map externalizes the Grafana configuration to the k8s config map.  
    ```yaml
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: grafana-datasources
      namespace: monitoring
    data:
      prometheus.yaml: |-
        {
          "apiVersion": 1,
          "datasources": [
              {
                 "access":"proxy",
                 "editable": true,
                 "name": "prometheus",
                 "orgId": 1,
                 "type": "prometheus",
                 "url": "http://10.102.214.204:9090",
                 "version": 1
              }
          ]
        }
    ```
    - To apply this Grafana config map following ansible tasks have been used in `ansible-k8s-deployment.yaml`  
    ```yaml
    - name: copy /home/ubuntu/grafana-datasource-config.yaml
      copy:
        src: grafana-datasource-config.yaml
        dest: /home/ubuntu/grafana-datasource-config.yaml --namespace=monitoring
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: apply grafana-datasource-config.yaml
      command: kubectl apply -f /home/ubuntu/grafana-datasource-config.yaml --namespace=monitoring
    ```  
  - Create Grafana Deployment:
    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: grafana
      namespace: monitoring
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: grafana
      template:
        metadata:
          name: grafana
          labels:
            app: grafana
        spec:
          containers:
          - name: grafana
            image: grafana/grafana:latest
            ports:
            - name: grafana
              containerPort: 3000
            resources:
              limits:
                memory: "1Gi"
                cpu: "1000m"
              requests:
                memory: 500M
                cpu: "500m"
            volumeMounts:
              - mountPath: /var/lib/grafana
                name: grafana-storage
              - mountPath: /etc/grafana/provisioning/datasources
                name: grafana-datasources
                readOnly: false
        volumes:
          - name: grafana-storage
            emptyDir: {}
          - name: grafana-datasources
            configMap:
              defaultMode: 420
              name: grafana-datasources
    ```
    - To create the Grafana deployment following  tasks have been used in `ansible-k8s-deployment.yaml`  
    ```yaml
    - name: copy grafana-deployment.yaml
      copy:
        src: grafana-deployment.yaml
        dest: /home/ubuntu/grafana-deployment.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: apply grafana deployment.yaml
      command: kubectl apply -f /home/ubuntu/grafana-deployment.yaml --namespace=monitoring
    ```
  - Create Grafana Service:  
    - To access the Grafana dashboard using public IP address of the worker node following NodePort service has been configured in `grafana-service.yaml`     
    ```yaml
    apiVersion: v1
    kind: Service
    metadata:
      name: grafana
      namespace: monitoring
      annotations:
        prometheus.io/scrape: 'true'
        prometheus.io/port:   '3000'
    spec:
      selector:
        app: grafana
      type: NodePort
    ports:
      - port: 3000
        targetPort: 3000
        nodePort: 30002
    ```  
    - To apply this Grafana service following tasks have been used in `ansible-k8s-deployment.yaml`  
    ```yaml
    - name: copy grafana-service.yaml
      copy:
        src: grafana-service.yaml
        dest: /home/ubuntu/grafana-service.yaml
        owner: ubuntu
        group: ubuntu
        force: yes
    - name: apply grafana-service.yaml
      command: kubectl apply -f /home/ubuntu/grafana-service.yaml --namespace=monitoring
    ```  
#### Create Grafana Monitoring Dashboard for xyz-application
- To configure Grafana dashboard I have used following template.
- [kubernetes-monitoring](https://grafana.com/grafana/dashboards/12740-kubernetes-monitoring/)
- This dashboard was imported to Grafana using the import dashboard board option.
  ![image](https://github.com/user-attachments/assets/d8e90126-249b-48cb-90c4-c276767c2168)
- The configured k8s metric dashboard look likes below.
  ![image](https://github.com/user-attachments/assets/1c03c6d2-76ad-4f12-90b3-bf491e552dcd)





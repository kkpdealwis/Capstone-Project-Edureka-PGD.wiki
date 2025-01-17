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
- #### Maven Configuration - Jenkins
- To install the `maven` on the Jenkins server install the required maven version from Manage Jenkins -> Tools -> Maven as below.
- When adding the installer `Install from Apache` should be selected. Then required Apache version should be selected.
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

- xyz application deployment:
	-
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
	          prometheus.io/port: "9100"
	      spec:
	        containers:
	          - name: xyz-application-service-container
	            image: kkpdealwis93/xyz-repo-application:BUILD_NUMBER
	            ports:
	              - containerPort: 8080
	          - name: node-exporter
	            image: quay.io/prometheus/node-exporter:latest
	            ports:
	              - containerPort: 9100
	            args:
	              - "--path.procfs=/host/proc"
	              - "--path.sysfs=/host/sys"
	            volumeMounts:
	              - name: proc
	                mountPath: /host/proc
	                readOnly: true
	              - name: sys
	                mountPath: /host/sys
	                readOnly: true
	        volumes:
	          - name: proc
	            hostPath:
	              path: /proc
	          - name: sys
	            hostPath:
	              path: /sys
	  ```
	- In this deployment file, a sidecar node-exporter container is used to gather XYZ application container metrics and Prometheus will use this node-exporter to collect system-level metrics from the host where application container runs.
	- To enable gathering of system-level metrics hostPath volume mounts have been used for `/proc` and `/sys` directories.
	-



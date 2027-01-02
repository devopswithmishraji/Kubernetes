****
===============================================================================================================
Level: 1 Basic Pod YAML (apiVersion, kind, metadata, spec, containers, image, name)
===============================================================================================================
#Task 1 nginx-pod nginx Basic Pod manifes

apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
    - name: nginx-container
      image: nginx
=============================================
#Task 2 redis-pod redis Basic Pod manifest

apiVersion: v1
kind: Pod
metadata:
 name: redis-pod
spec:
 containers:
    - name: redis-container 
      image: redis

=============================================
#Task 3 apache-pod httpd Basic Pod manifest

apiVersion: v1
kind: Pod
metadata:
 name: apache-pod
spec:
 containers:
    - name: apache-container 
      image: httpd

=============================================
#Task 4 ubuntu-pod ubuntu Keep running: sleep 3600
apiVersion: v1
kind: Pod
metadata:
 name: ubuntu-pod
spec:
 containers:
    - name: ubuntu-container
      image: ubuntu 
      command: 
       - sleep 
       - 3600
       
=============================================
#Task 5 (BusyBox Pod) busybox Run: sleep 3600

apiVersion: v1
kind: Pod
metadata:
 name: busybox-pod
spec:
 containers:
    - name: busybox-container 
      image: busybox
      command: 
       - sleep 
       - 3600
=============================================
#Task 6 my-first-pod nginx:latest Basic Pod manifest

apiVersion: v1
kind: Pod
metadata:
    name: my-first-pod
spec:
  containers:
    - name: nginx-container
      image: nginx:latest
=============================================
#Task 7 frontend nginx:1.27 Basic Pod manifest

apiVersion: v1
kind: Pod
metadata:
    name: frontend
spec:
  containers:
    - name: frontend-container
      image: nginx:1.27
=============================================
#Task 8 backend redis:7 Basic Pod manifest

apiVersion: v1
kind: Pod
metadata:
    name: backend
spec:
  containers:
    - name: backend-container
      image: redis:7

=============================================
# Task 9 database mysql:8 Basic Pod manifest

apiVersion: v1
kind: Pod
metadata:
    name: database
spec:
  containers:
    - name: mysql-container
      image: mysql:8

=============================================
# Task 10 cache memcached Basic Pod manifest

apiVersion: v1
kind: Pod
metadata:
    name: cache
spec:
  containers:
    - name: memcached-container
      image: memcached
=============================================
# Task 11 python-app python:3.12 Command: python -m http.server 8000

apiVersion: v1
kind: Pod
metadata:
    name: python-app
spec:
  containers:
    - name: python-container
      image: python:3.12
      command:
        - python
        - -m
        - http.server
        - 8000

=============================================
# Task 12 alpine-pod alpine Command: sleep 3600

apiVersion: v1
kind: Pod
metadata:
    name: alpine-pod
spec:
  containers:
    - name: alpine-pod-container
      image: alpine
      command:
        - sleep
        - 3600

=============================================
# Task 13 nodejs node:22 Command: sleep infinity

apiVersion: v1
kind: Pod
metadata:
    name: nodejs
spec:
  containers:
    - name: nodejs-container
      image: node:22
      command:
        - sleep
        - infinity

=============================================
# Task 14 golang golang Command: sleep 3600


apiVersion: v1
kind: Pod
metadata:
    name: golang-pod
spec:
  containers:
    - name: golang-pod-container
      image: golang
      command:
        - sleep
        - 3600


=============================================
# Task 15 java-app openjdk:21 Command: sleep 3600

apiVersion: v1
kind: Pod
metadata:
    name: java-app
spec:
  containers:
    - name: java-pod-container
      image: openjdk:21
      command:
        - sleep
        - 3600


=============================================
# Task 16 ubuntu-shell ubuntu Command: bash ; Arguments: -c , sleep 3600

apiVersion: v1
kind: Pod
metadata:
  name: ubuntu-shell
spec:
  containers:
    - name: ubuntu-shell-container
      image: ubuntu
      command:
        - bash
      args:
        - -c
        - sleep 3600


=============================================
# Task 17 busybox-shell busybox Run: echo Hello Kubernetes

apiVersion: v1
kind: Pod
metadata:
    name: busybox-shell
spec:
  containers:
    - name: busybox-shell-container
      image: busybox
      command:
        - echo
        - "Hello Kubernetes"

=============================================
# Task 18 test-pod nginx Basic Pod manifest

apiVersion: v1
kind: Pod
metadata:
    name: test-pod
spec:
  containers:
    - name: test-container
      image: nginx


=============================================
# Task 19 practice-pod redis Basic Pod manifest

apiVersion: v1
kind: Pod
metadata:
    name: practice-pod
spec:
  containers:
    - name: redis-pod-container
      image: redis

=============================================

#Task 20 — Level 1 Mini Challenge
Without looking at previous YAMLs, create a Pod with:
Pod name: final-basic
Image: nginx
Container name: nginx-container

apiVersion: v1
kind: Pod
metadata:
  name: final-basic
spec:
  containers:
    - name: nginx-container
      image: nginx

===============================================================================================================
Level 2 – Metadata & Namespaces (Tasks 21–40)
===============================================================================================================
#Task 21 frontend nginx Label: app=frontend

apiVersion: v1
kind: Pod
metadata:
 name: frontend
 labels: 
    app: frontend
spec:
    containers:
      - name: frontend-container
        image: nginx

=============================================
#Task 22 backend redis Label: app=backend


apiVersion: v1
kind: Pod
metadata:
 name: backend
 labels: 
    app: backend
spec:
    containers:
      - name: backend-container
        image: redis

=============================================
#Task 23 mysql-db mysql:8 Labels: app=database , tier=backend

apiVersion: v1
kind: Pod
metadata:
 name: mysql-db
 labels: 
    app: database
    tier: backend
spec:
    containers:
      - name: mysql-db-container
        image: mysql:8

=============================================
#Task 24 apache-web httpd Labels: app=web , env=dev

apiVersion: v1
kind: Pod
metadata:
 name: apache-web
 labels: 
    app: web
    env: dev
spec:
    containers:
      - name: web-container
        image: httpd

    
=============================================
#Task 25 test-nginx nginx Labels: app=nginx , version=v1 , owner=vikash

apiVersion: v1
kind: Pod
metadata:
 name: test-nginx
 labels: 
    app: nginx
    version: v1
    owner: vikash
spec:
    containers:
      - name: test-container
        image: nginx

=============================================
#Task 26 notes-app nginx Annotation: owner=vikash

apiVersion: v1
kind: Pod
metadata:
 name: notes-app
 labels: 
    app: notes-app
 annotation:
    owner: vikash
spec:
    containers:
      - name: notes-app-container
        image: nginx

=============================================
#Task 27 shopping-app nginx Annotations: project=ecommerce , team=devops

apiVersion: v1
kind: Pod
metadata:
 name: shopping-app
 labels: 
    app: nginx
 annotations: 
    project: ecommerce  
    team: devops
    
spec:
    containers:
      - name: shopping-app-container
        image: nginx

    =============================================
    #Task 28 payment nginx Labels: app=payment , env=prod ; Annotation: owner=vikash

    apiVersion: v1
    kind: Pod
    metadata:
      name: payment
      labels: 
       app: payment
       env: prod
      annotations:
       owner: vikash
    spec:
        containers:
        - name: payment-container
          image: nginx

=============================================
#Task 29 inventory redis Labels: app=inventory , env=test ; Annotations: project=warehouse , managed-by=manual

apiVersion: v1
kind: Pod
metadata:
 name: inventory-redis
 labels: 
    app: inventory
    env: test
 annotations:
  project: warehouse
  managed-by: manual
spec:
    containers:
      - name: redis-container
        image: redis

=============================================
#Task 30 blog nginx Container name: blog-container

apiVersion: v1
kind: Pod
metadata:
 name: blog
spec:
    containers:
      - name: blog-container
        image: nginx

=============================================
Task 31 api-server nginx Container name: api-container

apiVersion: v1
kind: Pod
metadata:
 name: api-server
spec:
    containers:
      - name: api-container
        image: nginx

=============================================
Task 32 cache-server redis Container name: redis-container

apiVersion: v1
kind: Pod
metadata:
 name: frontend
 labels: 
    app: frontend
spec:
    containers:
      - name: frontend-container
        image: nginx
=============================================
#Task 33 frontend-v2 nginx Container name: nginx-container ; Labels: app=frontend , version=v2 ,env=dev

apiVersion: v1
kind: Pod
metadata:
 name: frontend-v2
 labels: 
    app: frontend
    version: v2
    env: dev
spec:
    containers:
      - name: nginx-container
        image: nginx
=============================================
#Task 34 nginx-dev nginx Namespace: dev (create the namespace first if it doesn't exist)

apiVersion: v1
kind: Pod
metadata:
 name: nginx-dev
 namespace: dev
spec:
    containers:
      - name: nginx-dev-container
        image: nginx
=============================================
#Task 35 redis-prod redis Namespace: production

apiVersion: v1
kind: Pod
metadata:
 name: redis-prod
 namespace: production
spec:
    containers:
      - name: redis-container
        image: redis
=============================================
#Task 36 apache-test httpd Namespace: test

apiVersion: v1
kind: Pod
metadata:
 name: apache-test
 namespace: test
spec:
    containers:
      - name: apache-container
        image: httpd
=============================================
#Task 37 demo busybox Namespace: dev ; Command: sleep 3600

apiVersion: v1
kind: Pod
metadata:
 name: demo
 namespace: dev
 command:
  - sleep
  - "3600"
spec:
    containers:
      - name: dev-container
        image: busybox
=============================================
#Task 38 analytics nginx Labels: app=analytics , env=stage ,team=data ; Annotations:owner=vikash , project=analytics

apiVersion: v1
kind: Pod
metadata:
 name: analytics
 labels: 
    app: analytics
    env: stage
    team: data
 annotations:
    owner: vikash
    project: analytics
spec:
    containers:
      - name: nginx-container
        image: nginx
=============================================
#Task 39 practice redis Container name: redis-container ; Labels: app=redis , version=v3 ; Annotation: trainer=chatgpt Kubernetes Pod YAML: 100-Task Practice Roadmap Page 3 of 9

apiVersion: v1
kind: Pod
metadata:
 name: practice
 labels: 
    app: redis
    version: v3
 annotations:
  trainer: chatgpt
spec:
    containers:
      - name: redis-container
        image: redis
=============================================

# Task 40 — Level 2 Mini Interview Challenge
Without looking at any previous YAML, create a Pod with:
Pod name: interview-pod
Namespace: dev
Container name: nginx-container
Image: nginx:latest
Labels: app=frontend , env=prod , version=v1
Annotations: owner=vikash , project=learning

apiVersion: v1
kind: Pod
metadata:
 name: interview-pod
 namespace: dev
 labels: 
    app: frontend
    env: prod 
    version: v1
 annotations: 
    owner: vikash  
    project: learning
spec:
    containers:
      - name: nginx-container
        image: nginx:latest

===============================================================================================================
Level 3 – Commands, Args, Env & Ports (Tasks 41–60) 
===============================================================================================================

# Task 41 nginx-port nginx Container name: nginx-container ; Expose container port: 80

apiVersion: v1
kind: Pod
metadata:
    name: nginx-port
spec:
  containers:
    - name: nginx-container
      image: nginx
      ports:
      - containerPort: 80
     

=============================================
# Task 42 redis-port redis Container name: redis-container ;
Container port: 6379

apiVersion: v1
kind: Pod
metadata:
    name: redis-port
spec:
  containers:
    - name: redis-container
      image: redis
      ports:
      - containerPort: 6379
=============================================
# Task 43 apache-port httpd Container port: 80

apiVersion: v1
kind: Pod
metadata:
    name: apache-port
spec:
  containers:
    - name: apache-container
      image: httpd
      ports:
      - containerPort: 80
=============================================
# Task 44 busybox-command busybox Run command: echo Hello
Kubernetes

apiVersion: v1
kind: Pod
metadata:
    name: busybox-command
spec:
  containers:
    - name: busybox-container
      image: busybox
      command:
        - echo
        - "Hello Kubernetes"
=============================================
# Task 45 busybox-sleep busybox Run: sleep 3600

apiVersion: v1
kind: Pod
metadata:
  name: busybox-sleep
spec:
  containers:
  - name: busybox-container
    image: busybox
    command:
    - sleep
    - "3600"

    

=============================================
# Task 46 ubuntu-command ubuntu Command: bash ; Arguments: -c , sleep
3600

apiVersion: v1
kind: Pod
metadata:
  name: ubuntu-command
spec:
  containers:
  - name: ubuntu-container
    image: ubuntu
    command:
    - bash
    args:
    - -c
    - sleep
    - "3600"
=============================================
# Task 47 python-server python:3.12 Run: python -m http.server 8000 ;
Expose port: 8000

apiVersion: v1
kind: Pod
metadata:
  name: python-server
spec:
    containers:
    - name: python-container 
      image: python:3.12 
      command:
        - python
        - -m
        - http.server
        - "8000"
      ports:
        - containerPort: 8000    

=============================================
# Task 48 node-app node:22 Command: node ; Arguments: -e ,
console.log("Hello Kubernetes")


apiVersion: v1
kind: Pod
metadata:
  name: node-app
spec:
  containers:
    - name: node-container
      image: node:22
      command: 
      - node
      args: 
      - -e
      - 'console.log("Hello Kubernetes")'


=============================================
#Task 49 env-demo nginx Env: APP_ENV=production

apiVersion: v1
kind: Pod
metadata: 
  name: env-demo
spec:
  containers:
    - name: nginx-prod-container
      image: nginx
      env: 
       - name: APP_ENV
         value: production

=============================================
# Task 50 database-env mysql:8 Env:
MYSQL_ROOT_PASSWORD=password123

apiVersion: v1
kind: Pod
metadata: 
  name: database-env
spec:
  containers:
    - name: database-container
      image: mysql:8
      env:
        - name: MYSQL_ROOT_PASSWORD
          value: "password123"



=============================================
# Task 51 multi-env nginx Env: APP_NAME=frontend ,
VERSION=v1 , ENV=dev


apiVersion: v1
kind: Pod
metadata: 
  name: multi-env
spec:
  containers:
    - name: nginx-container
      image: nginx
      env:
        - name: APP_NAME
          value: "frontend"
        - name: version
          value: v1
        - name: ENV
          value: dev
=============================================
# Task 52 redis-config redis Env: MODE=cache

apiVersion: v1
kind: Pod
metadata: 
  name: redis-config
spec:
  containers:
    - name: redis-container
      image: redis
      env:
        - name: MODE
          value: cache

=============================================
# Task 53 nginx-policy nginx:latest
imagePullPolicy: Always

apiVersion: v1
kind: Pod
metadata: 
  name: nginx-policy
spec:
  containers:
    - name: nginx-container
      image: nginx:latest
      imagePullPolicy: Always
      
=============================================
# Task 54 nginx-ifnot nginx imagePullPolicy: IfNotPresent

apiVersion: v1
kind: Pod
metadata: 
  name: nginx-ifnot
spec:
  containers:
    - name: nginx-container
      image: nginx
      imagePullPolicy: IfNotPresent  

=============================================
# Task 55 combined-app nginx Container name: web-container ; Port:
80 ; Env: APP=frontend

apiVersion: v1
kind: Pod
metadata: 
  name: combined-app
spec:
  containers:
    - name: web-container
      image: nginx
      ports: 
        - containerPort: 80
      env:
        - name: APP
          value: frontend
    
=============================================
# Task 56 backend-service redis Port: 6379 ; Env: ENV=production

apiVersion: v1
kind: Pod
metadata: 
  name: backend-service
spec:
  containers:
    - name: redis-container
      image: redis
      env:
        - name: ENV
          value: "production"
      ports:
        - containerPort: 6379

=============================================
# Task 57 worker busybox Command: sleep ; Args: 3600 ; Env:
ROLE=worker

apiVersion: v1
kind: Pod
metadata: 
  name: worker
spec:
  containers:
    - name: worker-container
      image: busybox
      env:
        - name: ROLE
          value: "worker"
      command: 
        - sleep
      args:   
        - "3600"


=============================================
# Task 58 api-server nginx Label: app=api ; Port: 8080 ; Env:
ENV=prod

apiVersion: v1
kind: Pod
metadata: 
  name: api-server
  labels: 
    app: api
spec:
  containers:
    - name: api-container
      image: nginx
      env:
        - name: ENV
          value: "prod"
      ports:
        - containerPort: 8080


=============================================
# Task 59 production-app nginx:1.27 Container: nginx-container ; Port: 80 ;
Env: APP_VERSION=v1 ;
imagePullPolicy: Always

apiVersion: v1
kind: Pod
metadata: 
  name: production-app
spec:
  containers:
    - name: nginx-container
      image: nginx:1.27
      imagePullPolicy: Always
      env:
        - name: APP_VERSION
          value: "v1"
      ports:
        - containerPort: 80 

=============================================
# Task 60 — Level 3 Capstone Challenge
Create a Pod with:
Pod name: shopping-cart
Namespace: production
Container name: cart-container
Image: nginx:latest
Labels: app=cart , tier=frontend
Annotation: owner=vikash
Port: 80
Environment: APP_ENV=production
Image pull policy: Always

apiVersion: v1
kind: Pod
metadata: 
  name: shopping-cart
  namespace: production
  labels: 
    app: cart 
    tier: frontend
  Annotation: 
    owner: vikash  
spec:
  containers:
    - name: cart-container
      image: nginx:latest
      imagePullPolicy: Always
      env:
        - name: APP_ENV
          value: "production"
      port: 
       - containerport: 80
===============================================================================================================
Level 4 – Storage, Config & Resources (Tasks 61–80)
===============================================================================================================

☐ Task 61 volume-demo nginx emptyDir volume: data-volume ; Mount:
/data


apiVersion: v1
kind: Pod
metadata:
  name: volume-demo
spec:
  containers:
   - name: nginx-container
     image: nginx
     volumeMounts:
      - name: data-volume
        mountPath: /data
  volumes:
    - name: data-volume
      emptyDir: {} 

=============================================

☐ Task 62 nginx-storage nginx Volume: html-volume ; Mount:
/usr/share/nginx/html

apiVersion: v1
kind: Pod
metadata:
  name:nginx-storage
spec:
    containers: 
     - name: volume-container
       image: nginx
       volumeMounts:
        - name: html-volume
          mountPath: /usr/share/nginx/html
    volumes:
     - name: html-volume
       emptyDir: {} 

=============================================
☐ Task 63 shared-volume Container 1:
nginx ;

Container 2:
busybox
Both containers share volume: shareddata ; Mount: /shared

apiVersion: v1
kind: Pod
metadata:
  name:shared-volume
spec:
  containers:
   - name: container1 #first-container 
     image: nginx
     volumeMounts:
        - name: shareddata
          mountPath: /shared

   - name: container2 #second-container
     image: busybox 
     volumeMounts:
      - name: shareddata
        mountPath: /shared
  volumes:
    - name: shareddata
      emptyDir: {} 



=============================================
☐ Task 64 log-container nginx Volume: logs ; Mount: /var/log/nginx

apiVersion: v1
kind: Pod
metadata:
  name: log-container
spec:
    containers:
     - name: log-container
       image: nginx
       volumeMounts:
        - name: logs
          mountPath: /var/log/nginx
    volumes:
      - name: logs
        emptyDir: {}

=============================================
☐ Task 65 cache-app redis emptyDir volume: cache-volume ; Mount:
/cache

apiVersion: v1
kind: Pod
metadata:
  name: cache-app
spec:
  containers:
    - name: redis-container
      image: redis
      volumeMounts:
       - name: cache-volume
         mountPath: /cache
  volumes:
    - name: cache-volume
      emptyDir: {}

=============================================
☐ Task 66 app-storage nginx Two volumes: config (mount
/etc/config ) and data (mount
/data )

apiVersion: v1
kind: Pod
metadata:
  name: app-storage
spec:
  containers:
    - name: nginx-container
      image: nginx
      volumeMounts:
        - name: config
          mountPath: /etc/config
        - name: data  
          mountPath: /data
  volumes:
    - name: config
      emptyDir: {}
    - name: data
      emptyDir: {}
           

=============================================
☐ Task 67 multi-volume ubuntu Command: sleep 3600 ; Volume: tempstorage ; Mount: /tmp/data


apiVersion: v1
kind: Pod
metadata:
  name: multi-volume
spec:
  containers:
    - name: ubuntu-container
      image: ubuntu
      command:
       - sleep
       - 3600
      volumeMounts:
        - name: tempstorage
          mountPath: /tmp/data
  volumes:
       - name: tempstorage
         emptyDir: {} 



=============================================
☐ Task 68 backup-app busybox Command: sleep 3600 ; emptyDir
volume: backup-volume ; Mount:
/backup

apiVersion: v1
kind: Pod
metadata:
  name: backup-app
spec:
  containers:
    - name: busybox-container
      image: busybox
      command:
        - sleep
        - "3600"
      volumeMounts:
        - name: backup-volume 
          mountPath: /backup
  volumes:
    - name: backup-volume
      emptyDir: {}




=============================================
☐ Task 69 ConfigMap: appconfig + nginx Pod
nginx ConfigMap data: APP_NAME=shopping ,
ENV=dev ; Use as env vars in nginx Pod


apiVersion: v1
kind: ConfigMap
metadata:
  name: appconfig
data:
  APP_NAME: shopping
  ENV: dev
---

apiVersion: v1
kind: Pod
metadata:
  name: nginx-appconfig
spec:
  containers:
    - name: nginx-container
      image: nginx
      envFrom: 
       - configMapRef:
            name: appconfig


=============================================
☐ Task 70 ConfigMap:
database-config
+ Pod
(any) ConfigMap data: DB_HOST=mysql ,
DB_PORT=3306 ; Use inside a Pod


apiVersion: v1
kind: ConfigMap
metadata:
  name: database-config
data:
  DB_HOST: mysql
  DB_PORT: "3306"

---
apiVersion: v1
kind: Pod
metadata:
  name: database
spec:
  containers:
    - name: mysql-container
      image: mysql
  volume:    
      envFrom: 
       - configMapRef:
            name: database-config

=============================================
☐ Task 71 Pod: configvolume
nginx (or any) Mount ConfigMap nginx-config as a
volume at /etc/config

apiVersion: v1
kind: ConfigMap
metadata:
  name: configvolume
data:
  test.txt: |
    hello kubernetes

---
apiVersion: v1
kind: Pod
metadata:
  name: nginx-config
spec:
  containers:
    - name: nginx-container
      image: nginx
      volumeMounts:
        - name: config-volume 
          mountPath: /etc/config
  volumes:
    - name: config-volume
      configMap:
        name: configvolume

    

=============================================
☐ Task 72 ConfigMap: appsettings + nginx
Pod
nginx ConfigMap data: LOG_LEVEL=INFO ,
APP_VERSION=v1 ; Inject into nginx
container


apiVersion: v1
kind: ConfigMap
metadata:
  name: appsettings
data:
  APP_VERSION: v1
  LOG_LEVEL: INFO

---
apiVersion: v1
kind: Pod
metadata:
  name: appsettings
spec:
  containers:
    - name: nginx-Container
      image: nginx
    envFrom:
      - configMapRef:
        name: appsettings

  

=============================================
☐ Task 73 Pod: backendconfig
redis Use ConfigMap redis-settings as
environment variables


apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers
=============================================
☐ Task 74 Pod: paymentservice
(production-style)
nginx ConfigMap: payment-config ; Env vars:
MODE=production , REGION=india
Section C — Secrets (Tasks 75–78)
Done Task Pod / Resource Image Secret & Injection Requirements


apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers
=============================================
☐ Task 75 Secret: db-secret
+ MySQL Pod
mysql Secret data: username=admin ,
password=password123 ; Use in MySQL
Pod

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers
=============================================

☐ Task 76 Pod: mysql-prod mysql:8 Use Secret mysql-secret for
MYSQL_ROOT_PASSWORD

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:

=============================================
☐ Task 77 Secret: apisecret + nginx Pod
nginx Secret data: API_KEY=mykey123 ; Inject
into nginx Pod

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 78 Pod: secure-app nginx Use Secret, ConfigMap, and direct
environment variables

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================

☐ Task 79 — resource-demo
Image: nginx
Requests: CPU 250m , Memory 256Mi
Limits: CPU 500m , Memory 512Mi

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 80 — Level 4 Production Challenge

Create a production Pod with:
Pod name: production-web
Image: nginx:latest
Container name: web-container
Labels: app=web , env=prod
ConfigMap: web-config
Secret: web-secret
Volume: web-data mounted at /data
Resources: Requests (CPU: 500m , Memory: 512Mi ) | Limits (CPU: 1 , Memory: 1Gi )
Level 5 – Advanced Production Pods (Tasks 81–100)
Section A — Liveness Probes (Tasks 81–84)
Done Task Pod Name Image Liveness Probe Configuration


apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 81 liveness-nginx nginx HTTP GET / on port 80 ; Initial delay:
10s ; Period: 5s

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 82 liveness-http nginx HTTP GET /health on port 8080

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 83 livenesscommand
busybox Command: sleep 3600 ; Liveness exec
command: cat /tmp/healthy

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 84 payment-api
(production Pod)
nginx HTTP liveness probe; Delay: 15s ; Period:
10s

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:

=============================================
☐ Task 85 readiness-nginx nginx Readiness probe: HTTP / on port 80

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 86 database-check mysql:8 Readiness probe using command:
mysqladmin ping

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 87 backend-service redis Add both readiness probe and liveness
probe

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 88 slow-app nginx Startup probe: HTTP / on port 80 ;
failureThreshold: 30 ;
periodSeconds: 10

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 89 java-service openjdk:21 Add startup probe
Section D — Init Containers 

Done Task Pod Name Main Container Init Container(s) & Behavior
☐ Task 90 init-demo nginx Init container: busybox ; Command: echo
Initialization Complete

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 91 database-init mysql Init container: busybox ; Command: echo
Preparing Database

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 92 app-with-config nginx Init container: busybox creates
/config/app.conf ; Shared volume with
main container

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 93 multi-init nginx Two init containers: (1) busybox , (2)
alpine

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 94 security-demo nginx Run container as user: 1000
( runAsUser: 1000 )

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 95 readonlycontainer
nginx readOnlyRootFilesystem: true

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 96 non-root-app nginx Do not run as root ( runAsNonRoot:
true ); User ID: 1001

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 97 — service-account-demo
Create ServiceAccount named app-sa
Create Pod named service-account-demo that uses app-sa

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 98 — web-production (Production Pod)
Image: nginx
Must include: labels, annotations, resources, readiness probe, liveness probe, and environment
variables

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:
=============================================
☐ Task 99 — ecommerce-app (Real Application Pod)
Frontend container: nginx
Backend sidecar container: redis
Must include: labels, ConfigMap, Secret, volume, probes, and resources

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:

=============================================
☐ Task 100 — Final Production-Ready Pod Challenge
Create a complete production-ready Pod with the following specifications:
Pod Name: shopping-platform
Metadata:
Labels: app=shopping , env=production , tier=frontend
Annotations: owner=vikash , project=ecommerce
Container:
Name: web-container
Image: nginx:latest
Port: 80
Configuration: ConfigMap, Secret, and environment variables
Storage: Volume named app-data mounted at /data
Reliability: Liveness probe, Readiness probe, and Startup probe
Resources:
Requests: CPU 500m , Memory 512Mi
Limits: CPU 1 , Memory 1Gi

apiVersion: v1
kind: Pod
metadata:
  name:
spec:
  containers:

=============================================
****

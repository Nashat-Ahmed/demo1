# demo1: CI/CD practice projects

Three small projects that practice the same DevOps flow: build an app, package it with Docker, and automate it with a Jenkins pipeline. Two of them also deploy to Kubernetes.

| Folder | App | Pipeline and deployment |
| --- | --- | --- |
| [`java-maven-app/`](java-maven-app) | Spring Boot app built with Maven | Jenkinsfile with a shared `script.groovy` (build JAR, build Docker image, deploy) |
| [`netflix/`](netflix) | Node.js and Express "Netflix-like" app with unit tests | Jenkinsfile (checkout, build, test, Docker build), Kubernetes Deployment and Service. It also has its own [README](netflix/README.md) |
| [`project1/`](project1) | Node.js and Express app | Jenkinsfile that builds the image, loads it into a kind cluster and deploys to Kubernetes, Ansible inventory |

## The problem and the solution

**Problem:** building, packaging and deploying an app by hand is repetitive, and mistakes slip in between steps.

**Solution:** a Dockerfile makes the app portable, a Jenkinsfile turns the steps into a repeatable pipeline, and Kubernetes manifests describe how to run it.

## Tech stack

Jenkins, Docker, Kubernetes (Minikube or kind), Maven and Java (Spring Boot), Node.js and Express, Ansible, Groovy.

## Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|git push| GH[GitHub: demo1]
    GH --> J[Jenkins pipeline]
    J --> B[Build: Maven or npm]
    B --> D[Docker image]
    D -->|java-maven-app and netflix| R[Docker Hub]
    D -->|project1| KIND[kind cluster]
    R --> K[Kubernetes Deployment]
    KIND --> K
    K --> S[Service]
    S --> U[User browser]
```

## Installation

Prerequisites: Git, Docker, Jenkins, and depending on the project: JDK 8 and Maven, Node.js 14 or later, `kubectl` with Minikube or kind.

```bash
git clone https://github.com/Nashat-Ahmed/demo1.git
cd demo1
```

## Commands

**java-maven-app**

```bash
cd java-maven-app
mvn package                                   # builds target/java-maven-app-*.jar
docker build -t <your-dockerhub-user>/webapp:jma-1.1 .
docker run -p 8080:8080 <your-dockerhub-user>/webapp:jma-1.1
```

**netflix**

```bash
cd netflix
npm install
npm test
npm start                                     # http://localhost:3000
docker build -t netflix-app:latest .
docker run -p 3000:3000 netflix-app:latest
kubectl apply -f deployment.yml               # set your Docker Hub image name first
kubectl apply -f service.yml
minikube service netflix-app-service
```

**project1**

```bash
cd project1/app
npm install
node server.js                                # http://localhost:3000 shows "DevOps Project Running"
docker build -t nodeapp:latest .
kind load docker-image nodeapp:latest --name kind
kubectl apply -f ../kubernetes/deployment.yml # replace IMAGE_PLACEHOLDER with nodeapp:latest first
kubectl apply -f ../kubernetes/service.yml
curl http://localhost:30007                   # NodePort 30007 (reachable from the kind node)
```

The Jenkinsfile in `project1/jenkins/` does the image build, `kind load` and `kubectl apply` steps for you and fills `IMAGE_PLACEHOLDER` with the build number tag.

**Jenkins:** create a Pipeline job from SCM, set the script path to the project's Jenkinsfile (for example `netflix/Jenkinsfile`), add a Docker Hub credential with the ID `docker-hub-repo` where the pipeline uses one, and click Build Now.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Jenkins: `mvn: command not found` | Maven is not installed on the agent | Install Maven, or add a Maven tool in Jenkins and put it on the pipeline path |
| Docker build fails with `COPY ./target/... not found` | The JAR was not built first | Run `mvn package` before `docker build` |
| `docker push` is denied | Not logged in, or the image name does not match your Docker Hub user | `docker login` and tag the image as `<your-user>/<name>:<tag>`. Use the same name in the build and the push |
| Pods in `ErrImagePull` or `ImagePullBackOff` | Placeholder image name (`your-dockerhub-username/...`) or a private image | Put your real image name in the manifest |
| project1 pod shows `ErrImageNeverPull` | The manifest uses `imagePullPolicy: Never` and the image is not in the kind node | Run `kind load docker-image <image> --name <cluster>` |
| netflix: `kubectl apply -f k8s/deployment.yaml` not found | The manifests sit in `netflix/` as `deployment.yml` and `service.yml` | Apply those file names from the `netflix/` folder |
| Jenkins stage `Build` with `docker` agent fails | Jenkins cannot reach Docker | Add the `jenkins` user to the `docker` group and restart Jenkins |
| Port already in use | Another process uses 3000 or 8080 | Stop it, or map another host port, for example `-p 3001:3000` |

## Screenshots

> Add real screenshots here. Suggested: each app running in the browser, the Jenkins stage view for each pipeline, and `kubectl get pods,svc`.
>
> **Placeholder:** netflix app response
>
> **Placeholder:** project1 Jenkins pipeline

# Jenkins Infrastructure

## Setup

1. Clone this repository
1. Create the environment file by copying the example environment file:
    ```terminal
    cp .env.example .env
    ```
1. Update the environment variables in `.env`.
    `DOCKER_GID` must be set to the value obtained using the following command:
    ```terminal
    stat -c '%g' /var/run/docker.sock
    ```
1. Launch the Jenkins controller using Docker Compose:
    ```terminal
    docker compose up -d
    ```
1. Open Jenkins in the browser by navigating to [http://raspberrypi.local:8081](http://raspberrypi.local:8081)
1. Follow the Jenkins setup steps by:
    1. Look up and enter the Admin-Password, and click on __Select plugins to install__
    1. At the top, click on __None__, and then __Install__ (_All required Plugins are already installed from the plugins.txt file while building the Docker image_)
    1. Enter the credentials for your admin user, and click on __Save and Continue__
    1. (Optional) Change your Jenkins URL
    1. Click on __Save and Finish__, and __Start using Jenkins__


### Docker Cloud Configuration

Next we must configure the Docker cloud agents required to build, test, and deploy any Angular frontend and Spring Boot backend application.

1. Build the Docker cloud agent images:
    ```terminal
    cd agents \
        && chmod +x build-images.sh \
        && ./build-images.sh \
        && cd .. \
        && docker image ls jenkins-docker-agent-*
    ```
    Each agent image explicitly creates `/home/jenkins/agent` and assigns it to
    the `jenkins` user. This path must match the **Remote File System Root** in
    the Docker agent template.
    The output should look like this, confirming that the images were built successfully:
    ```terminal
    IMAGE                             ID             DISK USAGE   CONTENT SIZE   EXTRA
    jenkins-docker-agent-docker:1.0   4ea7a6d63039        739MB          215MB        
    jenkins-docker-agent-gradle:1.0   33c982c804b3       1.07GB          338MB        
    jenkins-docker-agent-node:1.0     c778ae93d889        849MB          228MB        
    ```
1. Navigate to [__Manage Jenkins > Clouds__](http://raspberrypi.local:8081/manage/cloud)
1. Click on __New cloud__
1. Configure the new cloud as follows:
    |||
    |---|---|
    | Cloud name | docker |
    | Type | Docker |

    | Docker Cloud details ||
    |---|---|
    | Docker Host URI | unix:///var/run/docker.sock |
    | Enabled | `true` |

    | Docker Agent templates ||
    |---|---|
    | Labels | jenkins-docker-agent-node |
    | Enabled | `true` |
    | Name | jenkins-docker-agent-node |
    | Docker Image | jenkins-docker-agent-node:1.0 |
    | Instance Capacity | 1 |
    | Remote File System Root | /home/jenkins/agent |
    | Auslastung | Diesen Knoten exklusiv für gebundene Projekte reservieren |
    | Connect method | Connect with JNLP |
    | Connect method / User | jenkins |
    | Pull strategy | Never pull |
    |||
    | Labels | jenkins-docker-agent-gradle |
    | Enabled | `true` |
    | Name | jenkins-docker-agent-gradle |
    | Docker Image | jenkins-docker-agent-gradle:1.0 |
    | Instance Capacity | 1 |
    | Remote File System Root | /home/jenkins/agent |
    | Auslastung | Diesen Knoten exklusiv für gebundene Projekte reservieren |
    | Connect method | Connect with JNLP |
    | Connect method / User | jenkins |
    | Pull strategy | Never pull |
    |||
    | Labels | jenkins-docker-agent-docker |
    | Enabled | `true` |
    | Name | jenkins-docker-agent-docker |
    | Docker Image | jenkins-docker-agent-docker:1.0 |
    | Container settings / Mounts | type=bind,source=/var/run/docker.sock,destination=/var/run/docker.sock |
    | Instance Capacity | 1 |
    | Remote File System Root | /home/jenkins/agent |
    | Auslastung | Diesen Knoten exklusiv für gebundene Projekte reservieren |
    | Connect method | Connect with JNLP |
    | Connect method / User | jenkins |
    | Pull strategy | Never pull |

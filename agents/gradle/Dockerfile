FROM jenkins/inbound-agent:jdk21

USER root

RUN install -d -o jenkins -g jenkins /home/jenkins/agent

USER jenkins

WORKDIR /home/jenkins/agent

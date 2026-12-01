#!/user/bin/env groovy

library identifier: "jenkins-shared-library@main", retriever: modernSCM(
    [$class: 'GitSCMSource',
    remote: 'https://github.com/patheems/devops-bootcamp-08-jenkins-jenkins-shared-library.git',
    credentialsId: 'github-credentials'])
def gv

pipeline {
    agent any
    tools {
        maven 'maven-3.10'
    }
    stages {
        stage("init") {
            steps {
                script {
                    gv = load "script.groovy"
                }
            }
        }
        stage("increment version") {
            steps {
                script {
                    echo 'Incrementing app version'
                    sh 'mvn build-helper:parse-version versions:set \
                        -DnewVersion=\\\${parsedVersion.majorVersion}.\\\${parsedVersion.minorVersion}.\\\${parsedVersion.nextIncrementalVersion} \
                        versions:commit'
                    def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
                    def version = matcher[0][1]
                    env.IMAGE_NAME = "$version-$BUILD_NUMBER"
                }
            }
        }
        stage("build jar") {
            steps {
                script {
                    buildJar()
                }
            }
        }

        stage("build and push image") {
            steps {
                script {
                    buildImage 'justphit/demo-app:$IMAGE_NAME'
                    dockerLogin()
                    dockerPush 'justphit/demo-app:$IMAGE_NAME'
                }
            }
        }

        stage("deploy") {
            steps {
                script {
                    gv.deployApp()
                }
            }
        }
    }
}

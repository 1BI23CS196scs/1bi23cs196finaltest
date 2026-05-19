pipeline {
 agent any
 tools {
	maven 'Maven'
	jdk 'jdk'
 }
 stages {
	stage('Build') {
		steps {
			sh 'mvn clean package'
		}
	}
	stage('Test') {
		steps {
			sh 'mvn test'
		}
	}
	stage('Run Application') {
		steps {
			sh 'java -jar target/1bi23cs196finaltest-1.0-SNAPSHOT.jar'
		}
	}
 }
 post {
	success {
		echo 'Build and deployment successful!'
	}
	failure {
		echo 'Build failed!'
	}
 }
}

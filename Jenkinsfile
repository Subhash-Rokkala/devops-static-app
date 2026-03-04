pipeline{
agent any
 stages{
	stage('git checkout'){
	    steps{
		checkout scmGit(branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[credentialsId: 'GitCred', url: 'https://github.com/Subhash-Rokkala/devops-static-app.git']])
	    }
	}
	stage('create custom image using docker file'){
	    steps{
		sh 'docker build -t frontend-app .
	    }
	}
	stage('running a container '){
	    steps{
		sh 'docker run -itd --name frontendContainer -p 4000:80 frontend-app'
	    }
	}

  }
}


pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting source code'
            }
        }

        stage('Compile') {
            steps {
                sh 'javac Hello.java'
            }
        }

        stage('Run') {
            steps {
                sh 'java Hello'
            }
        }
	stage('Test') {
    		steps {
        	   sh 'echo "Testing Java application..."'
        	   sh 'test -f Hello.class'
        	   sh 'echo "Test passed!"'
    	    }
	}
    }
}
